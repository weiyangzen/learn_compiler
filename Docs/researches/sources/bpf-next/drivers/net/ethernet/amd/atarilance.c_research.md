# Research: sources/bpf-next/drivers/net/ethernet/amd/atarilance.c

Source group: `group-002386-a482205d3fbf`
Grouped report: `Docs/researches/groups/group-002386-a482205d3fbf_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/atarilance.c`
Purpose/integration: Atari VME/ST/TT LANCE driver with manual hardware probing over fixed candidate addresses, per-board copy behavior (`slow_memcpy`), Riebl/PAM card-type detection, reserved-memory avoidance, and direct module-managed lifetime. It plugs into net core without a bus framework and handles IRQ allocation during probe, not open.
Risks/study notes: `set_multicast_list()` returns immediately when `netif_running(dev)` is true, which is the opposite of normal `ndo_set_rx_mode` behavior and looks like a visible logic bug; probe logic also temporarily rewrites candidate memory/IO and bus-error vectors, so it is invasive by design. This file is a good study case for pre-modern, machine-specific probing and for how memory layout constraints leak into packet-buffer placement.
