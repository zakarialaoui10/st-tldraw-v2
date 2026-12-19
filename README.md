# st-tldraw
 
tldraw wrapper for streamlit

## Installation instructions

```sh
uv pip install st-tldraw
```

### Development install (editable)

When developing this component locally, install it in editable mode so Streamlit picks up code changes without rebuilding a wheel. Run this from the directory that contains `pyproject.toml`:

```sh
uv pip install -e . --force-reinstall
```

## Usage instructions

```python
import streamlit as st

from st_tldraw import st_tldraw

value = st_tldraw()

st.write(value)
```

## Build a wheel

To package this component for distribution:

1. Build the frontend assets (from `st_tldraw/frontend`):

   ```sh
   npm i
   npm run build
   ```

2. Build the Python wheel using UV (from the project root):
   ```sh
   uv build
   ```

This will create a `dist/` directory containing your wheel. The wheel includes the compiled frontend from `st_tldraw/frontend/build`.

### Requirements

- Python >= 3.10
- Node.js >= 24 (LTS)

### Expected output

- `dist/st_tldraw-0.0.1-py3-none-any.whl`
- If you run `uv run --with build python -m build` (without `--wheel`), you’ll also get an sdist: `dist/st-tldraw-0.0.1.tar.gz`
