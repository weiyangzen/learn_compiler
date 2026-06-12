# Research: sources/coccinelle/tools/spgen/documentation/Makefile

## Purpose
Compiles the `spgen` LaTeX manual into `documentation.pdf`.

## Important APIs/Data Structures
- `sources := $(wildcard *.tex)`
- `manual := documentation.pdf`
- `docs` and `clean` targets
- `PDFLATEX_CMD=$(PDFLATEX) -halt-on-error`

## Control Flow
Unless cleaning, it imports shared project config, gathers `.tex` sources, and runs `pdflatex` twice on `documentation.tex` to resolve references. `clean` removes common LaTeX artifacts.

## Dependencies
Requires project make config and a working LaTeX toolchain with the configured `PDFLATEX` binary.

## Integration Points
Called from the parent `spgen/Makefile` via the `docs` or `world` targets.

## Risks
The rules are intentionally minimal; missing LaTeX packages or cross-reference failures surface directly from `pdflatex`.

## Test/Build Signals
Primary signal is successful generation of `documentation.pdf`. No separate tests are defined.
