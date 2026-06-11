# Research: sources/bpf-next/drivers/acpi/acpica/amlcode.h

Source group: `group-001020-30c73c2c3035`
Grouped report: `Docs/researches/groups/group-001020-30c73c2c3035_research.md`

## `sources/bpf-next/drivers/acpi/acpica/amlcode.h`
- Purpose: canonical AML opcode/argument/flag definitions derived from the ACPI spec, used by parser, interpreter, disassembler, and compiler.
- Important symbols: primary and extended opcode constants (`AML_NAME_OP`, `AML_METHOD_OP`, `AML_REGION_OP`, etc.), parser arg encodings (`ARGP_*`), interpreter arg encodings (`ARGI_*`), opcode flags (`AML_HAS_RETVAL`, `AML_CREATE`, `AML_NO_OPERAND_RESOLVE`), opcode classes/types, field flag masks, and `AML_METHOD_*` bit definitions.
- Integration role: supplies the numeric contract that dispatch tables and parser/interpreter logic depend on. Internal pseudo-opcodes like `AML_INT_METHODCALL_OP` let ACPICA represent non-literal parse/interpreter constructs.
- Dependencies: largely standalone constants, but consumers must align these values with opcode info tables elsewhere.
- Risks/study notes: comments explicitly say opcode type values are used in dispatch tables and must not change independently. Also note the packed 5-bit arg-type encoding in `u32 arg_types`; that explains many bitfield shifts elsewhere in the interpreter.
