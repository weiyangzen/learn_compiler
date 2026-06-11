# Research: sources/bpf-next/drivers/crypto/caam/intern.h

Source group: `group-001227-ffda4e015406`
Grouped report: `Docs/researches/groups/group-001227-ffda4e015406_research.md`

## `sources/bpf-next/drivers/crypto/caam/intern.h`
- Purpose: internal shared state and feature declarations for CAAM controller, job ring, RNG, crypto-engine, PM save state, and optional subsystem init hooks.
- Important symbols/configuration: `JOBR_DEPTH` from Kconfig, `CRYPTO_ENGINE_MAX_QLEN`, `struct caam_jrentry_info`, `struct caam_drv_private_jr`, `struct caam_ctl_state`, and `struct caam_drv_private`. Conditional init/exit prototypes or stubs gate algapi/hash/PKC/RNG/PRNG/QI support by Kconfig. `caam_get_dma_mask()` derives DMA width from `caam_ptr_sz`, `caam_dpaa2`, and OF compatibles.
- Dependencies: controller public header, crypto-engine, clock bulk data, debugfs wrappers, register-layout types from headers not shown here, and many Kconfig symbols.
- Integration role: this is the main private contract between `ctrl.c`, `jr.c`, RNG modules, debugfs, and other algorithm backends.
- Risks: large shared structs make cross-module coupling high. Several fields (`rng4_sh_init`, `virt_en`, `no_page0`, `optee_en`, PM state) drive subtle behavior across probe/suspend/resume paths.
- Study notes: for architecture-level understanding, this header is the best map of what state exists and who likely owns it.
