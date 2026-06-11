# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_pps.c

Source group: `group-001665-2e90f9be8e12`
Grouped report: `Docs/researches/groups/group-001665-2e90f9be8e12_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pps.c`
- Purpose: full panel power sequencer management for eDP/LVDS-related hardware state, including VDD forcing, panel power on/off, backlight gating, delay initialization, register programming, VLV/BXT sequencer ownership, reset/reinit, and debugfs exposure.
- Important symbols/configuration: `intel_pps_lock/unlock`, `with_intel_pps_lock`, `intel_pps_vdd_{on,off}[_unlocked]`, `intel_pps_{on,off}[_unlocked]`, `intel_pps_backlight_{on,off,power}`, `pps_init_delays`, `pps_init_registers`, `wait_panel_*`, `vlv_*pps*` helpers, `intel_pps_init`, `intel_pps_init_late`, `intel_pps_encoder_reset`. Timing comes from BIOS registers, VBT, and spec maxima, then is converted into SW delays and HW register programming.
- Dependencies: MMIO access via PPS register helpers, power domains/wakerefs, DP connector/encoder state, VBT panel data, DPIO/PLL helpers on VLV/CHV, delayed workqueues, jiffies/ktime, and debugfs.
- Integration role: this is the synchronization layer that makes AUX transactions and panel sequencing safe. It mediates panel/VDD state during bring-up, runtime backlight control, suspend/resume recovery, and platform-specific port/PPS ownership changes.
- Risks: locking discipline is delicate. The code explicitly requires power-domain references to be acquired outside `pps.mutex`, then held while the mutex is taken. Unlocked entry points assume the caller already obeys that contract. VLV/CHV PPS stealing/detaching is especially subtle, and BIOS-inherited register state can leave VDD or mismatched delays behind. Many waits are timeout-based and hardware behavior is platform-specific.
- Study notes: useful reading order is `intel_pps_init()` -> `pps_initial_setup()` -> `pps_init_delays()` -> `pps_init_registers()` -> `pps_vdd_init()`, then the runtime paths for `intel_pps_vdd_on_unlocked()` and `intel_pps_on_unlocked()`. Delay selection uses `max(BIOS, VBT)` with spec fallback, then forces HW backlight delays to `1` because software waits manually.
