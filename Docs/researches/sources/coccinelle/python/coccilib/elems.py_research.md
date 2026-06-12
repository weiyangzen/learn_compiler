# Research: sources/coccinelle/python/coccilib/elems.py

## Purpose
Defines lightweight Python wrapper classes used to represent locations, comments, and list-like metavariable values exposed to Python semantic patch code.

## Important APIs/Data Structures
Classes are `Location`, `Comment`, `ElemBase`, and `TermList`. `Location` stores file and range metadata, `Comment` stores before/middle/after text, and `TermList` carries a printable summary plus indexed elements.

## Control Flow
Control flow is minimal: constructors assign fields, `TermList.__getitem__` exposes indexing, and `TermList.__str__` returns the summary expression string.

## Dependencies
No imports or external dependencies.

## Integration Points
Instances are created from `yes_pycocci.ml` when OCaml metavariable bindings are projected into Python objects. Scripts and output helpers then consume these objects.

## Risks
The classes are intentionally thin and perform no validation, so upstream marshaling must provide values in the expected shape and type.

## Test/Build Signals
Import success and correct object construction from the OCaml bridge are the relevant signals.
