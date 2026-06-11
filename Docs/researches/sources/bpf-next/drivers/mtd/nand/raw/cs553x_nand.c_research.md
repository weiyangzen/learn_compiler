# Research: sources/bpf-next/drivers/mtd/nand/raw/cs553x_nand.c

Source group: `group-002337-7db5e85b7de6`
Grouped report: `Docs/researches/groups/group-002337-7db5e85b7de6_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/cs553x_nand.c`
- Purpose: driver for AMD CS5535/CS5536 Geode companion-chip NAND controllers discovered through MSRs, with MMIO execution of generic NAND operations and simple 1-bit Hamming ECC.
- Important symbols/config:
  - MSR constants discover controller presence, BARs, and flash-vs-IDE pin muxing.
  - `struct cs553x_nand_controller` combines `nand_controller`, `nand_chip`, and MMIO base.
  - `cs553x_exec_op()` walks generic NAND operations instruction-by-instruction through `cs553x_exec_instr()`.
  - ECC is host-side hardware-assisted: `cs_enable_hwecc()`, `cs_calculate_ecc()`, and `rawnand_sw_hamming_correct`.
- Dependencies/integration:
  - Uses x86 `rdmsrq()`, direct `ioremap()`, raw NAND op API, and flash BBT support.
  - Module init scans up to four controller slots, instantiates each with `nand_scan()`, then registers MTD devices in a second pass.
- Risks:
  - PIO/I/O-port mode is explicitly unsupported; only MMIO BARs work.
  - `cs553x_cleanup()` dereferences `controllers[i]` before checking whether it is NULL, which looks like a teardown bug.
  - Timing MSRs are defined but not actively programmed here; the driver assumes firmware/platform setup.
- Study notes: the probe path is unusual because it is pure `module_init` hardware discovery, not PCI/platform. Start at `cs553x_init()`, then `cs553x_init_one()`, then the generic `exec_op` path.
