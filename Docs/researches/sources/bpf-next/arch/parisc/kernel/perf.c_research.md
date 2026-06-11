# Research: sources/bpf-next/arch/parisc/kernel/perf.c

Source group: `group-000804-404d12144bf7`
Grouped report: `Docs/researches/groups/group-000804-404d12144bf7_research.md`

## `sources/bpf-next/arch/parisc/kernel/perf.c`
- Purpose: legacy PA-RISC performance-counter driver for PCX-U/PCX-W family CPUs, exposed as a misc device and programmed through “intrigue” diagnostic registers.
- Important symbols/configuration: interface selection via `perf_processor_interface` (`ONYX_INTF`, `CUDA_INTF`), open/close serialization with `perf_enabled`, RDR metadata tables `perf_rdr_tbl_U/W`, writable RDR lists `perf_rdrs_U/W`, bitmask tables `perf_bitmasks` and `_piranha`, file ops (`perf_open`, `perf_write`, `perf_ioctl`), programming helpers (`perf_config`, `perf_stop_counters`, `perf_rdr_read_ubuf`, `perf_rdr_clear`, `perf_write_image`, `perf_rdr_write`). `perf_images.h` supplies the canned images.
- Dependencies: miscdevice/proc/uaccess infrastructure, PA-RISC CPU type data, Runway MMIO, and assembly helpers from `perf_asm.S`.
- Integration role: user space writes a 32-bit image selector, the driver picks a canned microcode/config image, programs RDRs plus Runway registers, and later exposes counter snapshots via ioctl.
- Risks: single-open design, no obvious SMP affinity enforcement beyond comments, multiple raw `printk()` debug traces remain in hot paths, `perf_write_image()` `ioremap()`s without a visible `iounmap()`, and safety is based on trusted built-in images rather than arbitrary user-supplied payloads.
- Study notes: focus on the RDR abstraction. The tables describe widths/word counts/write-control masks, and the driver merges image bits with existing hardware state before shifting them into diagnostic registers.
