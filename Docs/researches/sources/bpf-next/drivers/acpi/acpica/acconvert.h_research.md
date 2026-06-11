# Research: sources/bpf-next/drivers/acpi/acpica/acconvert.h

Source group: `group-001019-03bffc4238d0`
Grouped report: `Docs/researches/groups/group-001019-03bffc4238d0_research.md`

## `sources/bpf-next/drivers/acpi/acpica/acconvert.h`
- Purpose: comment-conversion and ASL/AML round-trip support declarations for the ASL compiler/disassembler path.
- Important symbols/config: comment-state constants (`ASL_COMMENT_*`, `AML_COMMENT_*`); converter/disassembler functions like `cv_process_comment()`, `cv_capture_comments()`, `cg_write_aml_comment()`, `cv_switch_files()`.
- Dependencies: only active under `ACPI_ASL_COMPILER`; uses parse objects, parse state, comment/file node structs defined elsewhere.
- Integration role: preserves and reattaches comments while converting between source-like ASL forms and parsed AML/disassembly structures.
- Risks: comment placement is stateful and parse-tree attached, so ordering bugs can silently distort regenerated ASL rather than failing loudly.
- Study notes: this header is paired with the converter-only members added to `union acpi_parse_object` in `aclocal.h`.
