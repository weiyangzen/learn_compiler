# Research: sources/bpf-next/include/linux/mtd/hyperbus.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/hyperbus.h`
- Purpose: abstraction for HyperBus memory devices and controllers.
- Key symbols: command-bit macros (`HYPERBUS_RW`, `HYPERBUS_AS`, `HYPERBUS_BT`), `enum hyperbus_memtype`, `struct hyperbus_device`, `struct hyperbus_ops`, `struct hyperbus_ctlr`, register/unregister APIs.
- Dependencies/integration: wraps a `map_info` plus device-tree/controller linkage and exposes controller-specific burst read/write/copy/calibration hooks. Risk/study notes: controller ops own non-default address-space access and calibration; `hyperbus_register_device()` expects `np` and `ctlr` to be pre-populated, so probe order matters.
