# Research: sources/bpf-next/drivers/net/ethernet/netronome/Makefile

Source group: `group-002601-3e16650c1e1a`
Grouped report: `Docs/researches/groups/group-002601-3e16650c1e1a_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/Makefile`
Purpose: Top-level build glue for Netronome Ethernet drivers.

Important symbols/configuration:
- `obj-$(CONFIG_NFP) += nfp/` delegates all implementation to the `nfp` subdirectory when `CONFIG_NFP` is enabled.

Dependencies:
- Purely Kbuild integration; depends on `CONFIG_NFP`.

Integration role:
- Minimal aggregator connecting vendor-level directory to the actual `nfp` composite driver.

Risks:
- None in logic; it just forwards build control.

Study notes:
- Real composition happens in `netronome/nfp/Makefile`.
