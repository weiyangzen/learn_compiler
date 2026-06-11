# Research: sources/binutils-gdb/sim/ppc/hw_init.c

Source group: `group-000638-cc2c80eeabe3`
Grouped report: `Docs/researches/groups/group-000638-cc2c80eeabe3_research.md`

## `sources/binutils-gdb/sim/ppc/hw_init.c`
- Purpose/integration: pseudo-devices for simulator initialization: raw file DMA (`file`), literal data injection (`data`), binary loading/mapping (`load-binary`/`map-binary`), and stack/bootstrap setup (`stack`).
- Important symbols/risks/study notes: `dma_file`, `hw_data_init_data_callback`, `update_for_binary_section`, `hw_binary_init_data_callback`, `create_ppc_elf_stack_frame`, `create_ppc_chirp_bootargs`, and `hw_stack_ioctl`; it depends on BFD, device instances, and psim register/memory APIs. Risks: several paths assume single-cell address/size models, `ppc-xcoff` stack creation is unfinished, shared libraries are rejected, and `data` currently only supports integer properties.
