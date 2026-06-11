# Research: sources/bcc/src/python/bcc/disassembler.py

Source group: `group-000076-565d518230b0`
Grouped report: `Docs/researches/groups/group-000076-565d518230b0_research.md`

## `sources/bcc/src/python/bcc/disassembler.py`
- Purpose: converts raw eBPF instruction bytes and BPF map ctypes into human-readable text.
- Important symbols/configuration: `BPFInstrFields`/`BPFInstr` model 64-bit eBPF instructions; `BPFDecoder.opcodes` maps opcode byte to mnemonic/format; `disassemble_prog()` formats a full program; `MapDecoder` prints key/value layout for map ctypes.
- Dependencies: `ctypes` for binary overlays; `get_table_type_name` from `.table` for map type names.
- Integration role: used by `BPF.disassemble_func()` and `BPF.decode_table()` for introspection/debugging rather than loading/attaching.
- Risks: helper-name table `bpf_helpers` is static and visibly incomplete versus modern kernels, so newer helper IDs render as unknown; opcode table coverage is manual and any missing/changed encoding degrades output; map printing handles bitfields via exception-driven fallback, which is brittle.
- Study notes: `lddw` consumes two instructions and returns a skip count; map FD loads are recognized when upper 32 bits are zero; `MapDecoder.get_ct_name()` preserves nested struct/union/array shape well enough to inspect BCC-generated ctypes.
