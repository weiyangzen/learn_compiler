# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/spctrl/src/spctrl.c

Source group: `group-003329-2f9517cfbf37`
Grouped report: `Docs/researches/groups/group-003329-2f9517cfbf37_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/spctrl/src/spctrl.c`

Purpose: implementation of SP firmware lifecycle management, including firmware upload to DDR, SP cache programming, DMEM init, and basic state/idle queries.

- Important symbols/configuration:
  - `struct spctrl_context_info` caches per-SP firmware state: copied DMEM init block, control/state DMEM addresses, entry point, allocated code address/size, program name.
  - `spctrl_cofig_info[N_SP_ID]` and `spctrl_loaded[N_SP_ID]` track per-SP runtime state.
  - `ia_css_spctrl_load_fw()`:
    - validates inputs,
    - fills `dmem_config`,
    - allocates DDR buffer with `hmm_alloc()`,
    - copies firmware with `hmm_store()`,
    - computes `ddr_data_addr = code_addr + ddr_data_offset`,
    - checks DMA alignment to `HIVE_ISP_DDR_WORD_BYTES`,
    - programs SP I-cache base and invalidates cache.
  - `ia_css_spctrl_start()` writes the DMEM init struct via `sp_dmem_store()`, programs `SP_START_ADDR_REG`, then sets `SP_RUN_BIT` and `SP_START_BIT`.
  - `ia_css_spctrl_unload_fw()` frees the cached DDR firmware allocation.
  - `ia_css_spctrl_get_state()` only reads state for `SP0_ID`, via `sp_address_of(sp_sw_state)`.
  - `sh_css_spctrl_reload_fw()` replays I-cache programming without reallocation.

- Dependencies:
  - HMM memory manager: `hmm_alloc()`, `hmm_store()`, `hmm_free()`.
  - SP hardware interface from `sp.h`: `sp_ctrl_store`, `sp_ctrl_setbit`, `sp_ctrl_getbit`, `sp_dmem_store`, `sp_dmem_load_uint32`, `sp_address_of`, register/bit macros.
  - AtomISP support headers: `ia_css_types.h`, `ia_css_spctrl.h`, `ia_css_debug.h`, `assert_support.h`.

- Integration role:
  - Main host-side bridge between firmware blobs and the SP execution environment.
  - Converts higher-level `ia_css_spctrl_cfg` input into hardware register writes and device-visible DMEM state.

- Risks:
  - `spctrl_cofig_info` appears misspelled but is used consistently; low functional risk, higher maintainability cost.
  - `ia_css_spctrl_get_state()` ignores `spctrl_state_dmem_addr` and only handles `SP0_ID`; multi-SP state handling looks incomplete in this view.
  - No synchronization around global per-SP state arrays.
  - `code_size` is stored in the context struct but never populated here.
  - `ia_css_spctrl_stop()` is declared in the header but absent from this file.
  - The pointer-width check only ensures `ia_css_ptr <= hrt_data`; other firmware/host ABI mismatches are not validated.

- Study notes:
  - The critical boot path is: host allocates/copies firmware to DDR -> programs SP I-cache base -> writes DMEM init descriptor -> sets SP start/run bits.
  - Pay attention to alignment and verbatim struct writes; those are likely failure points when porting or debugging firmware startup.
