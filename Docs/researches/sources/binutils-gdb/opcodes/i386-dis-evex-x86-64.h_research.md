# Research: sources/binutils-gdb/opcodes/i386-dis-evex-x86-64.h

Source group: `group-000547-1960e80009b1`
Grouped report: `Docs/researches/groups/group-000547-1960e80009b1_research.md`

## `sources/binutils-gdb/opcodes/i386-dis-evex-x86-64.h`
- Purpose: x86-64-only EVEX dispatch shims.
- Important symbols: `X86_64_EVEX_0F384A`, `X86_64_EVEX_0F386D`, `X86_64_EVEX_0F3A07`, `X86_64_EVEX_0F3A77`, `X86_64_EVEX_MAP5_6F`.
- Dependencies: `VEX_W_TABLE`, `PREFIX_TABLE`, and top-level callers using `X86_64_TABLE(...)`.
- Integration role: gates opcode paths that are only valid in 64-bit mode before handing off to ordinary EVEX W/prefix tables.
- Risks: tiny but security/correctness-critical; if caller wiring is wrong, 32-bit decoding could expose invalid mnemonics or miss legal 64-bit-only ones.
- Study notes: use this file as the architecture filter layer when tracing any `X86_64_TABLE` reference from the main EVEX map.
