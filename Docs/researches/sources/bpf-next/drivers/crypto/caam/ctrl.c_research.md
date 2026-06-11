# Research: sources/bpf-next/drivers/crypto/caam/ctrl.c

Source group: `group-001227-ffda4e015406`
Grouped report: `Docs/researches/groups/group-001227-ffda4e015406_research.md`

## `sources/bpf-next/drivers/crypto/caam/ctrl.c`
- Purpose: top-level CAAM controller driver. It probes hardware, maps register blocks, detects SoC/era/features, initializes RNG state handles, enables QI/JR-related functionality, handles PM save/restore, and populates child platform devices.
- Important symbols: `run_descriptor_deco0()` executes descriptors directly on DECO0 for RNG instantiate/deinstantiate flows. `instantiate_rng()`/`deinstantiate_rng()` manage RNG4 state handles. `kick_trng()` programs entropy/self-test thresholds. `caam_ctrl_rng_init()` coordinates repeated instantiation attempts with adaptive entropy delay. `caam_probe()` is the main integration hub.
- Dependencies: OF/platform framework, register definitions in `regs.h`, descriptor construction helpers, internal driver state from `intern.h`, debugfs support, optional DPAA/QI support, MC bus versioning, clock bulk APIs, IOMMU, PM hooks, and device-tree/SOC matching.
- Integration role: owns the controller-wide `caam_drv_private`, exports `caam_dpaa2`, sets globals like `caam_ptr_sz` and `caam_little_end` indirectly via probe-time register inspection, initializes debugfs, QI presence, blob support, RNG state, and then spawns JR child devices with `devm_of_platform_populate()`.
- Risks: probe behavior is heavily platform-conditional (`mc_en`, `optee_en`, `virt_en`, i.MX page0 access, clock tables, entropy delay quirks), so regressions can be very SoC-specific. RNG init loops on `-EAGAIN` and mutates TRNG parameters dynamically; failures here block controller bring-up. PM resume removes/re-adds RNG deinstantiation actions, which is subtle resource lifecycle logic.
- Study notes: this is the control-plane anchor for the subset. Read it together with `intern.h`, `jr.c`, and `caamrng.c` to understand ownership boundaries between controller, job rings, and consumers.
