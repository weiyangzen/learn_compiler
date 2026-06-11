# Research: sources/bpf-next/arch/sparc/kernel/starfire.c

Source group: `group-000892-c894720ca38c`
Grouped report: `Docs/researches/groups/group-000892-c894720ca38c_research.md`

## `sources/bpf-next/arch/sparc/kernel/starfire.c`
- Purpose: Starfire/E10000 platform support for detecting the machine and translating interrupt routing metadata.
- Important symbols: global `this_is_starfire`, `check_if_starfire()`, `starfire_hookup()`, `starfire_translate()`, `struct starfire_irqinfo`.
- Dependencies: PROM device tree (`/ssp-serial`), UPA I/O helpers `upa_readl()/upa_writel()`, and Starfire-specific UPAID/HWMID translation rules.
- Integration role: provides board-local translation register bookkeeping used by interrupt setup/xcall paths on Starfire-capable systems.
- Risks/study: uses linked-list global state with panic/halt-on-failure behavior; `imap_slots` reuse logic and sentinel `0xdeadbeaf` are worth checking when auditing interrupt routing corner cases.
