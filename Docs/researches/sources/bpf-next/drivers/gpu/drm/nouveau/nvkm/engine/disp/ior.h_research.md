# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/ior.h

Source group: `group-001739-c9f78fd59f64`
Grouped report: `Docs/researches/groups/group-001739-c9f78fd59f64_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/ior.h`
Defines the core display output-resource abstraction `struct nvkm_ior` for DAC/SOR/PIOR blocks, including armed/async state, DP/TMDS side state, and the per-generation vtable `struct nvkm_ior_func`. It centralizes per-output capabilities such as routing, power, link training, HDMI infoframes/audio, HDA, and backlight, and exports the constructor/find helpers plus many generation-specific implementations. Dependencies are `priv.h`, `nvkm_disp`, `nvkm_outp`, and AUX/I2C types; integration-wise, this is the contract every display-generation file fills in. Risk/study point: much behavior is encoded in function-pointer availability and bitfield state (`proto_evo`, `link`, `head`), so bugs often come from partial vtable population or mismatched armed vs async state.
