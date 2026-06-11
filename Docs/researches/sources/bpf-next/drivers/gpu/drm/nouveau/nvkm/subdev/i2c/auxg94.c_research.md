# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/auxg94.c

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/auxg94.c`
- Purpose: G94-era hardware AUX backend.
- Important symbols/config: `g94_i2c_aux_init()/fini()/xfer()`, `g94_i2c_aux_new_()`, and `g94_i2c_aux` function table.
- Dependencies: generic AUX core plus direct MMIO at `0x00e4xx` registers and optional `aux_autodpcd` hook.
- Integration role: implements low-level AUX transactions and interrupt-bit assignment for older GPUs using the shared AUX framework.
- Risks: “magic” handshake bits (`unksel`, `ureq`, `urep`) are undocumented; transaction retries and status decoding are register-specific and fragile.
- Study notes: return convention is mixed: negative errno on hard failure, otherwise AUX reply code derived from status bits.
