# Research: sources/bpf-next/drivers/net/ethernet/ibm/ehea/ehea.h

Source group: `group-002473-c9ac1811228c`
Grouped report: `Docs/researches/groups/group-002473-c9ac1811228c_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/ehea/ehea.h`
Primary public header for the eHEA driver: constants, bitfield helpers, queue/resource objects, adapter/port state, and exported cross-file APIs.

- Important symbols/config: queue sizing (`EHEA_DEF_ENTRIES_*`, `EHEA_MAX_*`), busmap constants (`EHEA_BUSMAP_START`, shifts/masks), thresholds, speed enums, broadcast/multicast registration bits, `EHEA_BMASK_*` helpers.
- Key structs: `hw_queue`, `ehea_qp`, `ehea_cq`, `ehea_eq`, `ehea_mr`, `ehea_port_res`, `ehea_port`, `ehea_adapter`, plus firmware handle tracking arrays for kdump/crash cleanup.
- Dependencies: Linux net/core/platform APIs, IBM ebus/IO headers, and later headers build on these types.
- Integration role: shared vocabulary and state layout used by `ehea_main.c`, `ehea_qmr.c`, `ehea_hw.h`, and `ehea_phyp*.{c,h}`.
- Risks: many queue sizes and counts assume power-of-two-minus-one semantics; misuse will break ring masking logic elsewhere. `EHEA_MAX_PORT_RES` and fixed arrays cap scaling.
- Study notes: the driver treats memory regions and queue resources as first-class kernel objects, with explicit firmware handles retained for reboot/crash/DLPAR flows.
