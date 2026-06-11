# Research: sources/bpf-next/drivers/scsi/script_asm.pl

Source group: `group-003272-024deba5fe21`
Grouped report: `Docs/researches/groups/group-003272-024deba5fe21_research.md`

## `sources/bpf-next/drivers/scsi/script_asm.pl`
Purpose: single-pass Perl assembler that translates NCR 53c7x0/53c8x0 SCSI SCRIPTS assembly into generated C headers (`script.h`, `scriptu.h`) containing instruction arrays and patch metadata.

Important symbols/configuration: command-line `-s` options influence globals like `$prefix` and `$ncr7x0_family`; `%scsi_phases`, `%operators`, `%registers` define syntax and encoding tables; `patch()`, `parse_value()`, and `parse_conditional()` implement relocation and instruction-field encoding; main loop parses labels, `ABSOLUTE`, `RELATIVE`, `EXTERNAL`, `ENTRY`, `MOVE`, `SELECT`, `WAIT`, `SET/CLEAR`, `JUMP/CALL/INT`, `RETURN/INTFLY`, `DISCONNECT`, `NOP`.

Dependencies: pure Perl plus input assembly syntax; output is C source/header data intended for other SCSI drivers that embed NCR script microcode.

Integration role: build-time code generator for binary tooling/firmware-like script blobs. It also emits `LABELPATCHES` and `EXTERNAL_PATCHES` arrays for runtime relocation/patching.

Risks: pervasive global mutable state and `eval` on parsed values make the parser permissive but brittle; diagnostics are line-oriented and syntax-dependent; only a subset of NCR assembler features is implemented, explicitly excluding some constructs; output format is ABI-relevant for any runtime loader expecting these arrays.

Study notes: this is effectively a domain-specific assembler plus relocation packer. Focus on the generated-array contract near the end, not just parsing.
