# Research: sources/bpf-next/net/mptcp/mptcp_pm_gen.h

Source group: `group-004100-357bc068870d`
Grouped report: `Docs/researches/groups/group-004100-357bc068870d_research.md`

## `sources/bpf-next/net/mptcp/mptcp_pm_gen.h`
- Purpose: header companion to the generated PM netlink code, exporting policies, ops table, and handler prototypes.
- Important symbols/config: extern declarations for all nested policy arrays and `mptcp_pm_nl_ops[11]`; prototypes for each `mptcp_pm_nl_*` doit/dumpit handler.
- Dependencies: generic netlink headers and `uapi/linux/mptcp_pm.h`.
- Integration role: compile-time contract between generated netlink scaffolding and handwritten PM handler implementations such as `pm_kernel.c`.
- Risks/study notes: because it is generated, consumers should treat names/signatures as spec-derived ABI, not ad hoc local declarations.
