# Research: sources/coccinelle/python/coccilib/__init__.py

## Purpose
Marks `coccilib` as a Python package and provides a short descriptive marker string.

## Important APIs/Data Structures
The file contains only the comment `# python infrastructure`; it exports no functions, classes, or constants.

## Control Flow
There is no runtime control flow beyond package import side effects from Python’s module loader.

## Dependencies
No imports or direct dependencies.

## Integration Points
Its main integration role is enabling `import coccilib` from the embedded Python runtime initialized by `yes_pycocci.ml`.

## Risks
The file provides no explicit package-level API, so behavior depends entirely on submodules being imported directly.

## Test/Build Signals
Successful Python import of `coccilib` is the only relevant signal.
