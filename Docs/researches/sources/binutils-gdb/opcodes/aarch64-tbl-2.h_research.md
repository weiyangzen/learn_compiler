# Research: sources/binutils-gdb/opcodes/aarch64-tbl-2.h

Source group: `group-000535-ee8808a9e7fe`
Grouped report: `Docs/researches/groups/group-000535-ee8808a9e7fe_research.md`

## `sources/binutils-gdb/opcodes/aarch64-tbl-2.h`

This is an auto-generated AArch64 opcode index header for GNU `opcodes`. Its only payload is `enum aarch64_opcode_idx`, which assigns stable symbolic names to entries in the separate `aarch64_opcode` table. The file’s stated purpose is diff stability and debugger readability: consumers can refer to `A64_OPID_*` names instead of raw table positions.

Important symbols are the enum members and their naming scheme: `A64_OPID_<encoding>_<mnemonic>[_<operand_type>]*`. The prefix embeds the opcode pattern and then the logical mnemonic/operand form, so aliases and related encodings appear as distinct IDs, e.g. `add`/`cmn`, `orr`/`mov`, scalar/SIMD/SVE/SME variants, and newer architectural extensions. `A64_OPID_MAX` is the terminal count/sentinel. Comments explicitly say operand modifiers are omitted from names unless needed for uniqueness.

Dependencies and integration role are narrow but central: this header depends on generation by `aarch64-gen` and on a separately defined `aarch64_opcode` table whose ordering must match the enum exactly. It is part of binutils’ AArch64 assembler/disassembler opcode metadata pipeline, likely used anywhere code wants a stable identifier for a specific instruction form instead of hard-coding numeric indices.

Main risks are regeneration drift and index-coupling. Because the enum is positional, any consumer that persists or assumes numeric values across generated versions is fragile. Manual edits are unsafe and will be overwritten. The file is also a useful architecture coverage map: it visibly spans base A64, AdvSIMD/crypto, SVE, SME, MOPS, RCpc/LSE-style atomics, and many aliases, so studying clusters of adjacent entries is the fastest way to understand how opcode families and mnemonic aliases are modeled.
