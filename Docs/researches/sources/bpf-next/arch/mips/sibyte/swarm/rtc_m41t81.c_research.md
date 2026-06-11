# Research: sources/bpf-next/arch/mips/sibyte/swarm/rtc_m41t81.c

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/sibyte/swarm/rtc_m41t81.c`
- Purpose/integration: bit-banged-through-SMBus RTC accessors for ST M41T81, used by SWARM persistent-clock hooks.
- Key symbols/deps: raw SMBus transactions in `m41t81_read()`/`m41t81_write()` against controller 1 registers, time conversion helpers `m41t81_set_time()`/`m41t81_get_time()`, and `m41t81_probe()`.
- Risks/study notes: write path does not propagate per-register write failures; `m41t81_set_time()` always returns 0. Time handling ignores century and assumes years are >= 2000.
