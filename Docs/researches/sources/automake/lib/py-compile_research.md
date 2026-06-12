# Research: sources/automake/lib/py-compile

## Purpose
`py-compile` byte-compiles Python files during installation in a way that works across Python versions and layout conventions. It bridges Automake install rules to Python's `py_compile` and version-specific bytecode cache layouts.

## Important APIs/Data Structures
- Shell state includes `PYTHON`, `basedir`, `destdir`, discovered `python_major`/`python_minor`, and the remaining file list.
- `usage_error` centralizes command-line validation.
- The implementation embeds small Python programs that iterate over `sys.argv[1:]` and invoke the appropriate compile path for old and new interpreter families.
- Version branching distinguishes Python 2 legacy `.pyc`/`.pyo` handling from Python 3 `__pycache__` conventions.

## Control Flow
- Startup validates `PYTHON`, ensuring `PYTHON -V` looks like a Python interpreter.
- The parser handles options that define source-relative and destination-relative installation roots.
- The script detects the interpreter major/minor version and then chooses among embedded Python snippets tailored for the relevant compilation API and cache layout.
- For each file it computes the destination path and compiles bytecode in the install tree, not just in the source tree.

## Dependencies
- Requires a working Python interpreter supplied by `PYTHON` or defaulted from the environment.
- Uses shell plus embedded Python, and minor shell tools for validation.
- Distributed through `lib/local.mk` for downstream installation support.

## Integration Points
- Generated install rules for `python_PYTHON` or related Automake Python primaries can invoke this helper.
- Complements `m4/python.m4`, which discovers interpreter and installation directories at configure time.
- Installed as an executable helper alongside other Automake auxiliary scripts.

## Risks
- Python version differences are the whole reason the script exists; edits can easily regress one interpreter family while fixing another.
- Installing into staged roots (`DESTDIR`) and cache-directory naming rules must stay aligned with current interpreter semantics.
- Failure modes can be confusing because some logic runs in shell and some in embedded Python.

## Test/Build Signals
- A valid build signal is creation of expected bytecode artifacts in the target install tree for representative Python versions.
- The script self-checks interpreter plausibility via `PYTHON -V` before doing work.
- Packaging/integration coverage is visible in `lib/local.mk`, and configure-side Python discovery lives in `m4/python.m4`.
