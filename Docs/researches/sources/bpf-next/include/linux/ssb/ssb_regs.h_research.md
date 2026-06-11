# Research: sources/bpf-next/include/linux/ssb/ssb_regs.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/ssb/ssb_regs.h`
- Purpose / key symbols / deps: foundational SSB address map and backplane register/SPROM definitions. Covers global MMIO regions, per-core config registers, backplane state bits, SPROM sizes/revisions/layouts through rev 8+, boardflag meanings, and address-match encoding.
- Integration / risks / study notes: this file is central to firmware parsing and low-level enumeration; many other SSB headers depend on these constants. Risks are very high if misused because fields vary by SPROM revision and endianness/packing assumptions are encoded only in comments/macros.
