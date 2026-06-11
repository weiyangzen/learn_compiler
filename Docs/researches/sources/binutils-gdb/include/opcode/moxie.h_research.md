# Research: sources/binutils-gdb/include/opcode/moxie.h

Source group: `group-000487-0d5d8cacbf8d`
Grouped report: `Docs/researches/groups/group-000487-0d5d8cacbf8d_research.md`

## `sources/binutils-gdb/include/opcode/moxie.h`
- Declares the compact opcode classification used to decode Moxie form1/form2/form3 instructions.
- Important symbols: instruction-shape constants (`MOXIE_F1_*`, `MOXIE_F2_*`, `MOXIE_F3_*`, `MOXIE_BAD`), `moxie_opc_info_t`, and extern form tables `moxie_form1_opc_info[128]`, `moxie_form2_opc_info[4]`, `moxie_form3_opc_info[16]`.
- Integration role: the decoder can dispatch first by instruction form and then by a small fixed lookup table keyed by opcode bits; `itype` encodes operand layout rather than ISA feature level.
- Dependencies: none in the header; all semantics live in the external tables and the decoder using them.
- Risks: instruction taxonomy is comment-defined and numeric; no flags for CPU variants or extensions; table sizes are fixed and part of the ABI, so opcode-space growth would require structural changes.
- Study notes: this is intentionally minimal. The key is understanding that the table index space is split by encoding form, not by mnemonic.
