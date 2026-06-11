# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/auxch.c

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/auxch.c`
- Purpose: generic NVKM DP AUX framework, including Linux `i2c_adapter` emulation on top of AUX transactions and lifecycle helpers.
- Important symbols/config: `nvkm_i2c_aux_i2c_xfer()`, acquire/release/init/fini helpers, `nvkm_i2c_aux_xfer()`, `nvkm_i2c_aux_lnk_ctl()`, constructor/destructor logic, and `nvkm_i2c_aux_i2c_algo`.
- Dependencies: Linux I2C core, mutexes, pad switching, and backend-provided `nvkm_i2c_aux_func`.
- Integration role: shared plumbing used by all AUX-capable pads, normalizing chunking (16-byte payloads), retries, and adapter registration.
- Risks: address-only support is backend-optional; chunking assumes max 16-byte AUX payloads; enabled-state and pad-mode locking must stay consistent to avoid deadlocks or `-EBUSY`.
- Study notes: this file is the central behavior layer; backend files mostly implement `xfer` and optional `lnk_ctl`.
