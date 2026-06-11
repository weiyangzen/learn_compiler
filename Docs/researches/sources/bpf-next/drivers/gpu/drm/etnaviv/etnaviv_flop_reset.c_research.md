# Research: sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_flop_reset.c

Source group: `group-001637-8db63a203b93`
Grouped report: `Docs/researches/groups/group-001637-8db63a203b93_research.md`

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_flop_reset.c`
- Purpose: new chip-specific “PPU flop reset” workaround path that emits a compute-style shader job to reset/unstick affected hardware.
- Important symbols/configuration: module param `force_flop_reset`; hardware match table `etnaviv_flop_reset_db`; decision API `etnaviv_flop_reset_ppu_require()`; persistent payload init `etnaviv_flop_reset_ppu_init()`; runtime emission `etnaviv_flop_reset_ppu_run()`.
- Dependencies: command emission helpers, cmdbuf allocation, GPU identity/features, 3D state register header, driver-private persistent suballoc buffer.
- Integration role: `etnaviv_buffer_init()` can inject this sequence into the kernel ring before normal wait/link setup when the chip match or force flag says it is needed.
- Risks: this is highly hardware-specific and uses hardcoded shader instructions plus fixed image dimensions/offsets. It assumes `PIPE_3D` availability and valid MMU mapping for the persistent payload.
- Study notes: the persistent buffer packs input image, output image, and shader code into one cmdbuf allocation; the command sequence programs OpenCL-like state via `VIVS_CL_*` and `VIVS_PS_*` registers.
