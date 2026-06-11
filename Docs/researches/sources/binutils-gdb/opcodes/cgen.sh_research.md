# Research: sources/binutils-gdb/opcodes/cgen.sh

Source group: `group-000539-245140008ba6`
Grouped report: `Docs/researches/groups/group-000539-245140008ba6_research.md`

## `sources/binutils-gdb/opcodes/cgen.sh`
Purpose: shell driver that runs the Scheme CGEN generator and post-processes outputs into architecture-specific opcode support sources under `opcodes/`.

Important symbols/configuration:
- Usage contract: `cgen.sh action srcdir cgen cgendir cgenflags arch prefix arch-file opc-file options [extrafiles]`.
- `action` supports `opcodes` and `desc`; main path is `opcodes`.
- `ARCH` is uppercase-transformed from `arch`; both `@ARCH@`, `@arch@`, and `@prefix@` placeholders are substituted in generated files.
- `extrafiles` currently recognizes `opinst`, adding `-Q ${tmp}-opinst.c1`.
- Temporary file namespace uses `tmp-$$` to reduce collisions during parallel make.
- `header` injects a read-only “DO NOT EDIT” banner into generated outputs.

Dependencies:
- External CGEN executable/script (`${cgen}`) and Scheme entrypoint `${cgendir}/cgen-opc.scm`.
- Template inputs in source tree: `cgen-ibld.in`, `cgen-asm.in`, `cgen-dis.in`.
- Build helper `${rootdir}/move-if-change` to avoid rewriting unchanged outputs.
- Standard Unix tooling: `rm`, `tr`, `sed`, `cat`, shell `case`.

Integration role:
- This is the bridge between architecture description files (`.cpu`, `.opc`) and checked-in/generated C sources such as `*-desc.[ch]`, `*-opc.[ch]`, `*-asm.c`, `*-dis.c`, `*-ibld.c`, optionally `*-opinst.c`.
- It performs both generation and final architecture-specific token substitution/templating.

Risks:
- `set -e` makes failures fail-fast, but partial temp files may remain until the next run.
- Variable handling is old-shell style and lightly quoted; paths/options containing spaces would be fragile.
- In the `desc` branch, `-f "${archflags}"` appears even though earlier parsing stores `options`, suggesting either external environment dependence or a latent variable-name bug in this partial view.
- Template insertion via `sed` depends on exact marker lines (`/ -- assembler routines/`, `/ -- disassembler routines/`).

Study notes:
- `move-if-change` implies generated files are intended for source control or incremental rebuild stability.
- The `opinst` extra file gates semantic-analysis-related generation rather than being always produced.
- `desc` mode is a reduced path for ports that only need descriptor/opcode headers.
