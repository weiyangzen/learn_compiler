# Research: sources/binutils-gdb/gdbserver/linux-amd64-ipa.cc

Source group: `group-000405-8f9940ee7eb6`
Grouped report: `Docs/researches/groups/group-000405-8f9940ee7eb6_research.md`

## `sources/binutils-gdb/gdbserver/linux-amd64-ipa.cc`
- x86-64/x32 in-process agent support for fast tracepoints: saved-register mapping, IPA tdesc lookup from xstate index, jump-pad allocation, and description prewarming.
- Important symbols: `x86_64_ft_collect_regmap`, `supply_fast_tracepoint_registers`, `get_raw_reg`, `get_ipa_tdesc`, `alloc_jump_pad_buffer`, `initialize_low_tracepoint`.
- Depends on x86 xstate support, AMD64 target-description builders, and `mmap`; on x32 it manually searches low virtual addresses because `MAP_32BIT` is unavailable.
- Integration role: companion to server-side fast-tracepoint code, ensuring injected agent code can interpret collector register snapshots and get the same target description variants as gdbserver.
- Risks/study notes: allocation strategy is architecture-mode sensitive; on 64-bit it only guarantees reachability for code mapped in low 2GB, so high-address shared libraries may be out of range as comments note.
