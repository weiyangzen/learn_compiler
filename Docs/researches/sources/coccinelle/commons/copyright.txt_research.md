# Research: sources/coccinelle/commons/copyright.txt

## Purpose
`copyright.txt` is the concise copyright and warranty notice for the `commons` library. It identifies the primary copyright holders, points readers to the LGPL 2.1 license with the project’s linking exception, and notes that some files derive from compatible third-party sources.

## Important APIs/data structures
- No code APIs or executable data structures are defined.
- The substantive data is the ownership attribution:
  - `Copyright (C) 2010 INRIA, University of Copenhagen DIKU`
  - `Copyright (C) 1998-2009 Yoann Padioleau`
- It also contains a legal metadata statement about incorporated third-party content preserving original notices.

## Control flow
- The document’s logic is declarative:
  - identify owners;
  - grant redistribution/modification under LGPL 2.1 plus linking exception;
  - disclaim warranty;
  - clarify that some embedded external-source files retain original notices.

## Dependencies
- Depends semantically on `license.txt`, which contains the full license text and linking exception details.
- Refers to “affected files” in the directory, so it is coupled to the provenance of other source files such as `dumper.ml`.

## Integration points
- Used as repository/legal documentation for distributors, maintainers, and downstream packagers.
- Supports the provenance story for files copied or adapted from external sources in `commons` and `ocamlextra`.

## Risks
- If this notice diverges from actual file provenance, downstream redistribution may become legally ambiguous.
- The note about third-party-derived files is high-level; maintainers still need file-local notices to remain accurate.

## Test/build signals
- No runtime tests or build instructions are present.
- The text is a build/distribution signal that the library is intended to ship with explicit legal metadata rather than as anonymous utility code.
