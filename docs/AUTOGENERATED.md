# API Reference
## scripts/generate_docs.py

- **function**: `read_text_safe`

```
def read_text_safe(path: Path) -> str:
```

- **function**: `find_files`

```
def find_files(patterns: List[str]) -> List[Path]:
```

- **function**: `extract_ts_js_symbols`

```
def extract_ts_js_symbols(path: Path) -> List[Tuple[str, str, str]]:
```

- **function**: `extract_python_symbols`

```
def extract_python_symbols(path: Path) -> List[Tuple[str, str, str]]:
```

- **function**: `extract_go_symbols`

```
def extract_go_symbols(path: Path) -> List[Tuple[str, str, str]]:
```

- **function**: `generate_markdown`

```
def generate_markdown(sections: List[Tuple[str, str, str, str]]) -> str:
```

- **function**: `extract_snippet`

```
def extract_snippet(content: str, name: str) -> str:
```

- **function**: `main`

```
def main() -> int:
```

