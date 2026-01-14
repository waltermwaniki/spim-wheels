# spim-wheels

Vendor wheels for [spim-drivers](https://github.com/AllenNeuralDynamics/pyrig/tree/main/spim-drivers).

These are proprietary SDK wheels that cannot be distributed via PyPI. Download from [Releases](https://github.com/waltermwaniki/spim-wheels/releases).

## Available Wheels

| Package | Version | SDK |
|---------|---------|-----|
| egrabber | 24.09.0.5 | [Euresys eGrabber](https://www.euresys.com/en/Products/Machine-Vision-Software/Open-Source-Cameras/eGrabber-for-Coaxlink-and-Grablink) |

## Usage

Reference in your `pyproject.toml`:

```toml
[tool.uv.sources]
egrabber = { url = "https://github.com/waltermwaniki/spim-wheels/releases/download/v1/egrabber-24.09.0.5-py2.py3-none-any.whl" }
```
