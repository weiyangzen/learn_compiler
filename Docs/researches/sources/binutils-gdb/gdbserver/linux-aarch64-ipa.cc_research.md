# Research: sources/binutils-gdb/gdbserver/linux-aarch64-ipa.cc

Source group: `group-000405-8f9940ee7eb6`
Grouped report: `Docs/researches/groups/group-000405-8f9940ee7eb6_research.md`

## `sources/binutils-gdb/gdbserver/linux-aarch64-ipa.cc`
- AArch64 in-process agent support for fast tracepoints: raw-register mapping, IPA target description, jump-pad allocation, and tracepoint initialization.
- Important symbols: `aarch64_ft_collect_regmap`, `supply_fast_tracepoint_registers`, `get_raw_reg`, `get_ipa_tdesc`, `alloc_jump_pad_buffer`, and `initialize_low_tracepoint`.
- Depends on tracepoint runtime, `linux-aarch64-tdesc.h`, `getauxval(AT_PHDR)`/`mmap`, and the jump-pad register layout agreed with `linux-aarch64-low.c`.
- Integration role: lives inside the injected in-process agent library, translating collector-saved register blocks into GDB regcache layout and ensuring executable jump-pad memory is placed within branch reach.
- Risks/study notes: comments explicitly say SVE, pointer authentication, MTE, and TLS are not yet supported in IPA mode; `get_ipa_tdesc` ignores its index because only one IPA tdesc exists here.
