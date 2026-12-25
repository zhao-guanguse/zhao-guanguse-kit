# zhao-guanguse-kit

Validate JSON files and print a normalized form.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m zhao_guanguse_kit.cli --help
```

```python
from zhao_guanguse_kit.core import ZhaoGuanguseTool

tool = ZhaoGuanguseTool()
print(tool)
```

## Layout

```
zhao_guanguse_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 zhao-guanguse
