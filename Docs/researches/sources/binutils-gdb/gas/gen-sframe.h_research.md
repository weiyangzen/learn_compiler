# Research: sources/binutils-gdb/gas/gen-sframe.h

Source group: `group-000210-a907ddc3f2ae`
Grouped report: `Docs/researches/groups/group-000210-a907ddc3f2ae_research.md`

## `sources/binutils-gdb/gas/gen-sframe.h`
Purpose: public declarations and internal data structures for SFrame generation.

Important symbols/configuration: `sframe_as_bad` suppresses hard errors when SFrames are merely opportunistic. Defines FRE location kinds (`NONE/REG/STACK`), invalid register marker, `struct sframe_row_entry`, `struct sframe_func_entry`, `struct sframe_xlate_ctx`, `enum sframe_xlate_err`, `sframe_get_abi_arch_callback`, `struct sframe_version_ops`, and `output_sframe`.

Dependencies/integration: ties DWARF FDE input (`struct fde_entry`) to SFrame output; used by `gen-sframe.c` and architecture hooks.

Risks: comments document semantic invariants not enforced by types, especially sticky bits (`mangled_ra_p`, `ra_undefined_p`) and `flex_p` meaning.

Study notes: `sframe_row_entry` is the key logical unit: one PC range plus enough CFA/FP/RA recovery state for stack tracing.
