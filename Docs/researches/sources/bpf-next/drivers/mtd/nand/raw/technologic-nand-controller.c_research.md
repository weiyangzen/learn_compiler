# Research: sources/bpf-next/drivers/mtd/nand/raw/technologic-nand-controller.c

Source group: `group-002344-f741213cd329`
Grouped report: `Docs/researches/groups/group-002344-f741213cd329_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/technologic-nand-controller.c`
Tiny exec-op NAND controller driver for Technologic Systems TS72xx boards using address-line tricks for control and busy sensing.

- `struct ts72xx_nand_data` keeps one controller/chip pair plus three derived MMIO windows: base data, control address line, and busy address line.
- The controller has no legacy callback layer; it implements `nand_controller_ops.exec_op` directly through `ts72xx_nand_exec_instr`, mapping each NAND instruction to `iowrite8[_rep]`, `ioread8[_rep]`, or `readb_poll_timeout`.
- ECC policy is deliberately simple: `ts72xx_nand_attach_chip` rejects on-host ECC and forces software Hamming when soft ECC is selected or unspecified.
- Probe expects exactly one child flash node beneath the controller fwnode, sets default ECC engine to soft, runs `nand_scan`, and registers partitions via `mtd_device_parse_register`.
- Risks: no multi-chip support, no DT parsing beyond “single child exists”, likely bug-prone lifetime handling around fwnodes (`probe` grabs child, `remove` puts controller fwnode instead), and no hardware ECC path.
