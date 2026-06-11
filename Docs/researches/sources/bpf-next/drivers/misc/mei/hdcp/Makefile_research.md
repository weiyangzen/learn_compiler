# Research: sources/bpf-next/drivers/misc/mei/hdcp/Makefile

Source group: `group-002307-5e9e799bdfa9`
Grouped report: `Docs/researches/groups/group-002307-5e9e799bdfa9_research.md`

## `sources/bpf-next/drivers/misc/mei/hdcp/Makefile`
Purpose: build rule for the HDCP client module.

Important symbols/configuration:
- `obj-$(CONFIG_INTEL_MEI_HDCP) += mei_hdcp.o`.

Dependencies:
- Controlled entirely by the Kconfig symbol above.

Integration role:
- Single-object module wiring.

Risks:
- None in logic; this is straightforward build plumbing.

Study notes:
- Confirms the HDCP implementation is self-contained in `mei_hdcp.c`.
