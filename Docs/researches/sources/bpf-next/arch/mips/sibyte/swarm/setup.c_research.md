# Research: sources/bpf-next/arch/mips/sibyte/swarm/setup.c

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/sibyte/swarm/setup.c`
- Purpose/integration: SWARM board-level early setup, board type string, bus-error handler, and persistent-clock glue over the two legacy RTC drivers.
- Key symbols/deps: `get_system_type()`, `swarm_be_handler()`, `swarm_rtc_type`, `read_persistent_clock64()`/`update_persistent_clock64()`, `plat_mem_setup()` selecting `bcm1480_setup()` or `sb1250_setup()`, probing both RTCs, and optional VGA console registration.
- Risks/study notes: RTC probe order means `m41t81_probe()` overwrites a prior Xicor match if both succeed. `update_persistent_clock64()` returns `-1` for no RTC rather than a standard errno.
