# Research: sources/bpf-next/sound/hda/controllers/intel.c

Source group: `group-004226-c94e55fa80f8`
Grouped report: `Docs/researches/groups/group-004226-c94e55fa80f8_research.md`

## `sources/bpf-next/sound/hda/controllers/intel.c`
Purpose: primary PCI HDA controller driver covering Intel and many compatible vendors/chipsets, with large quirk, PM, and probe policy surface.

Important symbols/configuration:
- Module params govern probing and runtime behavior: `model`, `position_fix`, `bdl_pos_adj`, `probe_mask`, `probe_only`, `jackpoll_ms`, `single_cmd`, `enable_msi`, `patch`, `beep_mode`, `dmic_detect`, `ctl_dev_id`, `power_save`, `pm_blacklist`, `power_save_controller`, `align_buffer_size`, `snoop`.
- Driver-type enum (`AZX_DRIVER_*`) and `AZX_DCAPS_*` capability macros encode chipset-specific behavior.
- Key exported/internal flows: `azx_create()`, `azx_first_init()`, `azx_probe_continue()`, PM hooks, IRQ position handling, VGA-switcheroo integration, and huge `azx_ids[]` PCI table.

Dependencies:
- PCI core, runtime/system PM, DMI/ACPI, i915 component hooks, vga_switcheroo, HDA core/controller helpers, optional patch firmware loading.
- Tracepoints defined via `intel_trace.h`.

Integration role:
- Central “policy layer” atop generic HDA core: chooses DMA/addressing/IRQ/snoop quirks, negotiates DSP-vs-HDA ownership on Intel systems, creates/probes codecs, and manages power/runtime behavior after registration.
- Supports delayed probing, retry loops (`AZX_DCAPS_RETRY_PROBE`), and GPU/display power coordination.

Risks:
- Very large quirk surface; behavior depends on a combination of PCI IDs, DMI tables, module params, and controller capability flags.
- `azx_probe_continue()` performs many staged operations; early failures free the card while deferred work and external subsystem interactions must remain synchronized.
- Position handling is heuristic-heavy (`azx_position_ok`, delayed IRQ work, `bdl_pos_adj`) and codec/runtime timing bugs are masked rather than eliminated.
- Conditional paths around i915 binding and vga_switcheroo can leave devices intentionally probed-but-disabled.

Study notes:
- Read in layers: params/quirks, creation/init, IRQ path, PM path, probe continuation, then PCI ID mapping.
- `driver_caps` is the main cross-cutting control plane; many branches key off it rather than direct vendor checks.
