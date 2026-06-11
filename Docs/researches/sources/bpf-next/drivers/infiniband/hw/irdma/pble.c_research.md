# Research: sources/bpf-next/drivers/infiniband/hw/irdma/pble.c

Source group: `group-001992-f070c0bc963d`
Grouped report: `Docs/researches/groups/group-001992-f070c0bc963d_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/pble.c`
- Purpose: manages PBLE (page-based list entry) resource memory, including carving FPM space into chunks, choosing direct vs paged SD backing, and allocating/freeing level-1/level-2 PBLE tables.
- Important symbols: `irdma_hmc_init_pble()` initializes PBLE accounting from the HMC PBLE object; `add_pble_prm()` grows available PBLE memory; `irdma_get_pble()` / `irdma_free_pble()` allocate/free PBLEs; `get_lvl1_pble()` / `get_lvl2_pble()` build single-level or root+leaf PBLE structures.
- Dependencies: tightly coupled to HMC primitives from `hmc.c`, PBLE metadata from `pble.h`, and generic device state from `osdep.h` / `protos.h`.
- Integration role: PBLE backing is set up after CEQs during `irdma_ctrl_init_hw()` and underpins memory registration / page list features elsewhere.
- Risks/study notes: PBLE growth can allocate new SDs on-demand while holding `pble_mutex_lock`, so failure paths must unwind both PBLE bookkeeping and HMC state. Direct-vs-paged policy changes with hardware generation and privilege. `add_pble_prm()` decides whether to program the SD based on `sd_entry->valid`, but also mutates that flag at the end, so ordering is subtle.
