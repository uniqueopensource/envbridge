<div align="center">

<h1>EnvBridge</h1>

**Move a notebook between Colab, Kaggle, Jupyter and VS Code.**

One command writes a converted copy and a cell-by-cell report.

[Website](https://uniqueoss.com) · [Releases](https://github.com/uniqueopensource/envbridge/releases) · [Issues](https://github.com/uniqueopensource/envbridge/issues)

[![Tests](https://github.com/uniqueopensource/envbridge/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/uniqueopensource/envbridge/actions/workflows/test.yml)
[![PyPI version](https://img.shields.io/pypi/v/envbridge?logo=pypi&logoColor=white&label=PyPI&color=3775A9)](https://pypi.org/project/envbridge/)
[![Docker pulls](https://img.shields.io/docker/pulls/uniqueoss/envbridge?logo=docker&logoColor=white&label=docker%20pulls&color=2496ED)](https://hub.docker.com/r/uniqueoss/envbridge)
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/uniqueopensource/envbridge/blob/main/examples/EnvBridge.ipynb)
[![Kaggle demo](https://img.shields.io/badge/Kaggle-Import_demo-1684aa)](https://github.com/uniqueopensource/envbridge/blob/main/README.md#kaggle)
[![View notebook](https://img.shields.io/badge/Jupyter-View_demo-e76f00)](https://github.com/uniqueopensource/envbridge/blob/main/examples/EnvBridge.ipynb)
[![Open in VS Code](https://img.shields.io/badge/VS_Code-Open_demo-007ACC)](https://vscode.dev/github/uniqueopensource/envbridge/blob/main/examples/EnvBridge.ipynb)
[![GitHub stars](https://img.shields.io/github/stars/uniqueopensource/envbridge?logo=github&label=stars&color=F5B301)](https://github.com/uniqueopensource/envbridge/stargazers)
[![License](https://img.shields.io/badge/license-MIT-2EA44F)](LICENSE)

</div>

**Windows (PowerShell)**

```powershell
irm https://raw.githubusercontent.com/uniqueopensource/envbridge/main/install.ps1 | iex
```

**Windows (Command Prompt)**

```bat
powershell -ExecutionPolicy ByPass -c "irm https://raw.githubusercontent.com/uniqueopensource/envbridge/main/install.ps1 | iex"
```

**macOS and Linux (Terminal)**

```sh
curl -fsSL https://raw.githubusercontent.com/uniqueopensource/envbridge/main/install.sh | sh
```

Works on a computer without Node.js or Python. Everything it needs comes along. Run it again any time to update.

Then run it. If the command is not found, open a new terminal window first.

```sh
envbridge training.ipynb --to kaggle
```

Move a saved Python notebook between Google Colab, Kaggle, Jupyter and VS Code. EnvBridge writes a separate notebook and a cell-by-cell report. Conversion runs locally without executing cells or installing their dependencies.

## Quick start

```sh
python -m pip install envbridge
envbridge training.ipynb --to kaggle --gpu auto
```

This creates `training.kaggle.ipynb`. Python 3.10+ is required. Existing output files are protected. Markdown is retained, and code outputs and execution counts are cleared so a new run starts clean.

| Target | Default dataset root | Default working root |
| --- | --- | --- |
| Colab | /content/data | /content |
| Kaggle | /kaggle/input | /kaggle/working |
| Jupyter | ./data | . |
| VS Code | ./data | . |

## Run with Docker

No Python needed. From the folder with your notebook:

```sh
docker run --rm -v "${PWD}:/work" uniqueoss/envbridge:0.1.0 training.ipynb --to kaggle
```

The command is the same in Bash, zsh and PowerShell.

## What changes

| Source | Example Kaggle result |
| --- | --- |
| `pd.read_csv('/content/drive/MyDrive/flowers/train.csv')` | `pd.read_csv('/kaggle/input/flowers/train.csv')` |
| `!pip install pandas` | `%pip install pandas` in the active kernel |
| Standalone Colab Drive import and mount cell | A note indicating where to supply data |
| `torch.device('cuda')` with `--gpu auto` | A CUDA availability check with a CPU fallback |

Attach or copy the dataset yourself. Kaggle dataset slugs can differ from Drive folder names. Use `--data-root` and `--work-root` to override the defaults. A dataset path rewrite does not transfer files. Other Colab APIs and shell commands stay in the notebook with review notes. Computed paths, custom imports, arbitrary GPU code and dependency version solving need manual review. Enable accelerator and internet access in the host's own settings when the workload requires them.

## Python API

```python
from envbridge import convert

report = convert("training.ipynb", "jupyter", data_root="./datasets", gpu="auto")
for item in report["cells"]:
    print(item["cell"], item["notes"])
```

Use `--json` for structured CLI output. Use `--output filename.ipynb` to choose the destination. To generate four sample outputs in a checkout, run `envbridge examples/source.ipynb --to TARGET` once for each target in the table, using lowercase.

## Kaggle

Download [EnvBridge.ipynb](https://raw.githubusercontent.com/uniqueopensource/envbridge/main/examples/EnvBridge.ipynb), create a notebook in Kaggle, and import the downloaded file. Enable internet for the installation cell. The sample creates its own input notebook and prints the resulting Kaggle code.

## Development

Run `python -m unittest discover -s tests -v`. The project uses the MIT license.

## Related tools

Before migrating a notebook that already fails, use [Notebook Doctor](https://github.com/uniqueopensource/notebookdoctor) to find the cells to fix first. If you need to rebuild its older Python dependencies, see [Depyore](https://github.com/uniqueopensource/depyore).

<!-- CONTRIBUTORS:START -->
<h2>Contributors <a href="https://github.com/uniqueopensource/envbridge/graphs/contributors"><img src="https://raw.githubusercontent.com/uniqueopensource/envbridge/main/.github/contributors/count.svg" alt="3" height="20" align="top"/></a></h2>
<p>
  <a href="https://github.com/KPhanindraReddy" title="KPhanindraReddy"><img src="https://raw.githubusercontent.com/uniqueopensource/envbridge/main/.github/contributors/kphanindrareddy.svg" width="40" height="40" alt="KPhanindraReddy"/></a>
  <a href="https://github.com/durgeshmatam" title="durgeshmatam"><img src="https://raw.githubusercontent.com/uniqueopensource/envbridge/main/.github/contributors/durgeshmatam.svg" width="40" height="40" alt="durgeshmatam"/></a>
  <a href="https://github.com/claude" title="claude"><img src="https://raw.githubusercontent.com/uniqueopensource/envbridge/main/.github/contributors/claude.svg" width="40" height="40" alt="claude"/></a>
</p>
<!-- CONTRIBUTORS:END -->
