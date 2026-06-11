# Research: sources/bpf-next/drivers/rapidio/switches/idt_gen3.c

Source group: `group-003119-eb81e2af99aa`
Grouped report: `Docs/researches/groups/group-003119-eb81e2af99aa_research.md`

## `sources/bpf-next/drivers/rapidio/switches/idt_gen3.c`
- Purpose: support for IDT RXS Gen3 switches with custom per-port routing-table layout and Gen3-specific hot-swap/error-management behavior.
- Important symbols: route ops `idtg3_route_add_entry/get_entry/clr_table`; EM hooks `idtg3_em_init` and `idtg3_em_handler`; `idtg3_shutdown()` disables repeated PW generation during shutdown; probe installs `idtg3_switch_ops` and disables hierarchical routing when enumerating.
- Dependencies: uses generic `rio_switch_ops` integration, standard config accessors, and Gen3 register map macros for PW, L2 routing, and per-port soft reset.
- Integration role: replaces generic routing with Gen3 table semantics and supplies a hardware-specific error-recovery strategy used by the common port-write path.
- Risks: only 8-bit route destIDs are accepted here; “global table” is emulated by broadcasting to all per-port tables or by reading the ingress-port table, so callers must tolerate that semantic mismatch; hot-swap recovery currently assumes insertion/reset, not full cable flap re-synchronization.
- Study notes: the comments explain an intentional divergence from the generic `rio_clr_err_stopped()` logic. This file is the clearest example of why switch-family ops exist.
