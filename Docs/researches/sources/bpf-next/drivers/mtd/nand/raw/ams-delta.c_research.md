# Research: sources/bpf-next/drivers/mtd/nand/raw/ams-delta.c

Source group: `group-002335-7cf115d4b8ac`
Grouped report: `Docs/researches/groups/group-002335-7cf115d4b8ac_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/ams-delta.c`
- GPIO-bitbanged raw NAND controller for the Amstrad E3/Delta: implements the modern `exec_op()` interface by driving CLE/ALE/NCE/NRE/NWE/data GPIOs directly, then uses the generic raw NAND core for scan/register/cleanup.
- Important symbols/config: `struct gpio_nand`, `gpio_nand_exec_op()`, `gpio_nand_{read,write}_buf()`, `gpio_nand_setup_interface()`, `gpio_nand_attach_chip()`, and the platform/of probe path that acquires GPIO descriptors and optionally board-specific probe hooks. Default ECC engine is set to software, with Hamming chosen if the chip left the algo unspecified.
- Risks/study notes: timing is only modeled through `tRP`/`tWP` `ndelay()` pulses, so the electrical contract is simplistic; write-protect is intentionally released before `nand_scan()` because the core lacks a better hook; if GPIO discovery/probe hooks do not fully populate read/write methods, probe aborts with “incomplete device configuration”.
