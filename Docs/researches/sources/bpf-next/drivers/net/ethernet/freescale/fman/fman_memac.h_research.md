# Research: sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_memac.h

Source group: `group-002455-b82651605af1`
Grouped report: `Docs/researches/groups/group-002455-b82651605af1_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_memac.h`
Thin declaration header for mEMAC initialization.

Important symbols/configuration:
- Declares `memac_initialization(struct mac_device *mac_dev, struct device_node *mac_node, struct fman_mac_params *params)`.

Dependencies/integration:
- Shared entry point used by MAC discovery/probing code to instantiate the mEMAC backend.

Study notes:
- All implementation detail lives in `fman_memac.c`; this header is just the type bridge.
