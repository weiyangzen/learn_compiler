# Research: sources/bpf-next/drivers/spi/spi-wpcm-fiu.c

Source group: `group-003312-7ab29a46300f`
Grouped report: `Docs/researches/groups/group-003312-7ab29a46300f_research.md`

## `sources/bpf-next/drivers/spi/spi-wpcm-fiu.c`
- Purpose: Nuvoton WPCM450 FIU SPI memory controller driver, focused on `spi-mem` operations via UMA (software-driven command engine) plus a memory-mapped direct-read window.
- Important symbols/config: FIU register byte offsets (`FIU_UMA_*`, `FIU_CFG`, `FIU_SPI_FL_CFG`), controller state `struct wpcm_fiu_spi`, op-shape dispatch table `wpcm_fiu_op_shapes[]`, direct-map limits `16 MiB` per CS / `64 MiB` total.
- Integration role: exposes only `spi_controller_mem_ops`; `supports_op()` filters to single-bit STR ops with controller-specific shapes, `exec_op()` dispatches to specialized handlers, `dirmap_create/read` expose the flash memory window for reads.
- Dependencies: clock framework, platform resources, optional syscon/regmap phandle `"nuvoton,shm"` for host-memory stalling, SPI memory core, OF match `"nuvoton,wpcm450-fiu"`.
- Risks: `wpcm_fiu_exec_op()` stalls host accesses before dispatch but does not unstall on the success path shown here; `wpcm_fiu_fast_read_match()` reports support for opcode `0x0b`, but `wpcm_fiu_fast_read_exec()` is a stub returning `-EINVAL`; several multi-step executors (`_4ba_exec`, `_rdid_exec`, `_dummy_exec`) ignore `wpcm_fiu_do_uma()` return codes and always return success.
- Study notes: the core design is “shape matching” for awkward controller semantics: normal ops, 4-byte address emulation, split RDID reads, and dummy-byte handling are all encoded as separate patterns.
