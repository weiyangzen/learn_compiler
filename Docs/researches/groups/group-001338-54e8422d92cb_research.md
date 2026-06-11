## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v10_0.h`
Purpose: minimal public declaration header for the GFX10 AMDGPU IP block.

Important symbols/configuration:
- `extern const struct amdgpu_ip_block_version gfx_v10_0_ip_block;` is the only exported symbol.
- Standard include guard `__GFX_V10_0_H__`.

Dependencies:
- Implicitly depends on `struct amdgpu_ip_block_version` being defined before inclusion; this header does not include the defining headers itself.

Integration role:
- Serves as the entry point other AMDGPU source files use to reference the GFX10 block descriptor.

Risks:
- Extremely thin header; any include-order mistake or struct definition change is surfaced elsewhere.
- Copyright banner has a visible typo (`dvanced`), which is harmless to codegen but worth noting for provenance hygiene.

Study notes:
- This file carries no behavior; the real logic must live in the corresponding `.c` implementation not shown here.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v10_0_cleaner_shader.h`
Purpose: embeds precompiled cleaner-shader machine code for GFX10 variants as C arrays.

Important symbols/configuration:
- `gfx_10_1_10_cleaner_shader_hex[]`
- `gfx_10_3_0_cleaner_shader_hex[]`
- Both are `static const u32` blobs, so inclusion creates TU-local copies.

Dependencies:
- Requires `u32` definition from kernel headers.
- Semantically paired with the assembly sources shown below; the blobs are ABI-sensitive firmware-like payloads.

Integration role:
- Provides immutable instruction streams that driver code can upload/point hardware at for register/LDS cleanup.

Risks:
- Any mismatch between these hex arrays and the `.asm` sources is hard to detect by inspection.
- Because they are raw instruction words, even small edits can silently break hardware behavior.
- `static` arrays in a header duplicate storage in every including translation unit.

Study notes:
- The two variants differ in a few control words and register-reset instructions, reflecting ASIC-specific behavior.
- Treat this file as generated/binary-tooling-adjacent, not hand-maintained logic.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v10_1_10_cleaner_shader.asm`
Purpose: human-readable source for the GFX10.1.10 cleaner shader that clears VGPRs, SGPRs, and LDS.

Important symbols/configuration:
- `shader main`, `asic(GFX10.1)`, `type(CS)`, `wave_size(32)`.
- Control-flow labels:
  - `label_0005` clears VGPRs in an unrolled loop.
  - `label_001F` clears LDS, only for the first wave.
  - `label_sgpr_loop` clears SGPRs.
- Starts with `S_BARRIER` to keep all waves resident before early exits.

Dependencies:
- Depends on AMD GPU shader assembler syntax and hardware conventions such as `first_wave`, `exec_lo/hi`, LDS writes, and trap temp registers.

Integration role:
- Documents the exact intent behind the hex blob in `gfx_v10_0_cleaner_shader.h`; comments explain occupancy assumptions and why the barrier is required.

Risks:
- Heavily relies on wave-layout and SGPR semantics (`s0`, `s1`, `m0`, `ttmp*`); portability across stepping/ASICs is low.
- Comments note only the first 64 dwords of a larger cleaner shader are present, so consumers must know the packaging convention.
- Commented-out flat-scratch clearing suggests architecture-specific caveats.

Study notes:
- The conditional `s_cmp_eq_u32 s0, 1` gates VGPR/LDS cleaning from firmware-set user data.
- SGPR clearing uses `s_movreld_b32` self-relative writes, which is central to understanding the generated hex.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v10_3_0_cleaner_shader.asm`
Purpose: GFX10.3 cleaner shader source, functionally similar to the GFX10.1 version but with architecture-specific register usage.

Important symbols/configuration:
- `shader main`, `asic(GFX10)`, `type(CS)`, `wave_size(32)`.
- Clears VGPRs, LDS, then SGPRs.
- Uses `s0` for the first-wave test and explicitly clears `flat_scratch_lo/hi`, unlike the 10.1 source.

Dependencies:
- Same AMD shader assembly environment as the 10.1 source.
- Paired with `gfx_10_3_0_cleaner_shader_hex[]` in the header blob file.

Integration role:
- Supplies the readable source of the packaged cleaner shader for GFX10.3-class hardware.

Risks:
- Header comment says “To turn this shader program on for complitaion…” and references renaming entry points; that suggests this file may be maintained with manual assembly workflow assumptions.
- Divergence from the GFX10.1 source is small but semantically important; easy place for regression if updates are not mirrored carefully.

Study notes:
- Compare this file directly against the 10.1 assembly to understand which register conventions changed between sub-generations.
- The absence of the initial `s_cmp_eq_u32` path means execution flow differs slightly from 10.1.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c`
Purpose: primary AMDGPU GFX11 IP block implementation covering firmware loading, queue/ring setup, RLC/IMU init, MQD programming, interrupts, reset, clock/power gating, cleaner shader enablement, and register dump/debug support.

Important symbols/configuration:
- Firmware declarations: many `MODULE_FIRMWARE(...)` entries for `pfp`, `me`, `mec`, `rlc`, `toc`, and multiple IP revisions.
- Core exported object: `const struct amdgpu_ip_block_version gfx_v11_0_ip_block`.
- Major function tables:
  - `gfx_v11_0_ip_funcs`
  - `gfx_v11_0_ring_funcs_gfx`
  - `gfx_v11_0_ring_funcs_compute`
  - `gfx_v11_0_ring_funcs_kiq`
  - `gfx_v11_0_rlc_funcs`
  - IRQ source function tables
- Key feature paths:
  - Firmware load modes: `AMDGPU_FW_LOAD_DIRECT`, `..._PSP`, `..._RLC_BACKDOOR_AUTO`
  - RS64 vs legacy CP firmware handling via `adev->gfx.rs64_enable`
  - Cleaner shader enablement in `gfx_v11_0_sw_init`
  - User queue enablement gated by firmware versions
- Important fixed sizes/constants:
  - `GFX11_NUM_GFX_RINGS`, `GFX11_MEC_HPD_SIZE`
  - MQD shadow / workarea sizes
  - golden register tables for selected IP revisions

Dependencies:
- Deeply tied to AMDGPU core (`amdgpu.h`, `amdgpu_gfx.h`, PSP/SMU/MES/userqueue helpers).
- Hardware register headers such as `gc_11_0_0_offset.h`, `*_sh_mask.h`, `irqsrcs_gfx_11_0_0.h`.
- Clear-state data from `clearstate_gfx11.h`.
- Cleaner shader blob from `gfx_v11_0_cleaner_shader.h`.
- RAS specialization hook from `gfx_v11_0_3.h`.

Integration role:
- This is the GFX11 backend for the AMDGPU IP-block framework: early/sw/hw init, suspend/resume, ring ops, interrupt handling, queue reset, and power-management hooks are all wired here.
- It bridges multiple subsystems: firmware/PSP, MES, ring scheduler, VM/GART, RAS, doorbells, sysfs, and debug/IP dump.

Risks:
- Firmware-version gating is extensive and revision-specific; wrong thresholds can silently disable features or break bring-up.
- Multiple firmware load paths and RS64/non-RS64 branches duplicate logic, increasing divergence risk.
- Reset flows are complex: soft reset, queue reset, MES reset, pipe reset fallback, and SR-IOV exceptions all behave differently.
- Raw packet emission helpers (`PACKET3_*`) are ABI-critical; size fields in ring function tables must stay in sync with emitted command streams.
- Register programming depends on exact IP version cases throughout; unsupported revisions often `BUG()` or default to minimal behavior.
- Cleaner shader enablement is security/sanitization relevant; wrong shader selection or size would affect post-queue cleanup.

Study notes:
- Good reading order is: `gfx_v11_0_early_init` -> `gfx_v11_0_init_microcode` -> `gfx_v11_0_sw_init` -> `gfx_v11_0_hw_init` -> `gfx_v11_0_cp_resume`.
- The file has three recurring themes:
  - firmware staging/loading,
  - queue/ring/MQD lifecycle,
  - low-level command emission and reset/interrupt handling.
- The ring emit helpers and MQD initializers are the most ABI-sensitive parts.
- `gfx_v11_0_wait_for_rlc_autoload_complete` is a central convergence point for autoloaded firmware and cache programming.
- `gfx_v11_0_sw_init` is the main policy hub for per-IP-version feature enablement.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.h`
Purpose: public header for the GFX11 AMDGPU block plus one mutex helper declaration.

Important symbols/configuration:
- `extern const struct amdgpu_ip_block_version gfx_v11_0_ip_block;`
- `int gfx_v11_0_request_gfx_index_mutex(struct amdgpu_device *adev, bool req);`

Dependencies:
- Requires `struct amdgpu_device` and `struct amdgpu_ip_block_version` declarations from includers; this header does not include them directly.

Integration role:
- Used by other GFX11-adjacent units, including the GFX11.0.3 RAS specialization file in this prompt.

Risks:
- Same include-order fragility as the GFX10 header.
- Copyright banner again has the `dvanced` typo.

Study notes:
- The only non-extern API exposed here is the GFX index mutex helper, which matches the reset logic implemented in `gfx_v11_0.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v11_0_3.c`
Purpose: GFX11.0.3-specific RAS/FED interrupt specialization layered on top of the generic GFX11 driver.

Important symbols/configuration:
- `gfx_v11_0_3_rlc_gc_fed_irq(...)` reads:
  - `regRLC_RLCS_FED_STATUS_0`
  - `regRLC_RLCS_FED_STATUS_1`
- Chooses between `adev->sdma.ras_if` and `adev->gfx.ras_if` based on SDMA FED bits.
- `gfx_v11_0_3_poison_consumption_handler(...)` triggers reset escalation when the FED interrupt arrives with `vmid == 0` and `pasid == 0`.
- Exports `struct amdgpu_gfx_ras gfx_v11_0_3_ras`.

Dependencies:
- Depends on `amdgpu` RAS infrastructure, SOC21 register accessors, GFX11 register/mask headers, and the shared `gfx_v11_0.h`.

Integration role:
- `gfx_v11_0_gpu_early_init()` in the main file assigns `adev->gfx.ras = &gfx_v11_0_3_ras` for `IP_VERSION(11, 0, 3)`, so this file overrides generic FED handling only for that revision.

Risks:
- Error routing is based on FED status register interpretation; misclassification sends poison handling to the wrong RAS block.
- SR-IOV and bare-metal paths diverge significantly.
- The poison-consumption workaround is narrow and policy-heavy: it directly escalates to GPU reset under specific metadata conditions.

Study notes:
- This file is small but operationally important; it is the visible per-revision hook point for RAS behavior.
- Focus on the separation between IRQ classification and reset policy.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v11_0_3.h`
Purpose: header exposing the GFX11.0.3-specific RAS hook structure.

Important symbols/configuration:
- `extern struct amdgpu_gfx_ras gfx_v11_0_3_ras;`

Dependencies:
- Requires `struct amdgpu_gfx_ras` to be declared by prior includes.

Integration role:
- Lets generic GFX11 code install GFX11.0.3-specific RAS behavior without embedding that logic in the main implementation file.

Risks:
- Minimal header; correctness depends entirely on the struct layout and the implementation in the companion `.c`.

Study notes:
- This is a classic per-revision override header: no logic, just a specialization hook.
