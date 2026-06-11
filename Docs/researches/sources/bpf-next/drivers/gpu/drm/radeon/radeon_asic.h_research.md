# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_asic.h

Source group: `group-001786-7bb0e7b8049b`
Grouped report: `Docs/researches/groups/group-001786-7bb0e7b8049b_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_asic.h`
Purpose: declaration hub for family-specific Radeon implementation entry points. It exposes the callable surface that `radeon_asic.c` plugs into `struct radeon_asic` tables and groups prototypes by hardware generation.

Important symbols/configuration: it defines a few small save-state structs used around MC/VGA transitions (`struct r100_mc_save`, `struct rv515_mc_save`, `struct evergreen_mc_save`) and then declares a very large set of generation-scoped functions: init/fini, suspend/resume, IRQ, register accessors, ring helpers, GART helpers, copy engines, HPD, PM/DPM hooks, VM operations, UVD/VCE helpers, and clock/temperature queries. Naming is regular: `r600_*`, `evergreen_*`, `si_*`, `cik_*`, etc., which mirrors the dispatch tables in `radeon_asic.c`.

Dependencies: this header assumes many Radeon/DRM/kernel types are already available (`struct radeon_device`, `struct radeon_ring`, `struct drm_encoder`, `struct seq_file`, `enum radeon_hpd_id`, and more). It therefore functions as an internal header in a controlled include environment rather than a standalone public API.

Integration role: it is the interface boundary between the ASIC-selection layer and the actual per-generation implementations. Without this header, `radeon_asic.c` could not type-check the callback assignments that define driver behavior.

Risks: the file is manually maintained and very large, so prototype drift is an obvious maintenance hazard. Because it relies on prior type visibility instead of including all required declarations itself, include-order mistakes can break builds or hide dependency edges. The breadth of the prototype surface also makes it easy for new family support to miss one required hook.

Study notes: use it as a map of subsystem coverage by generation. The fastest way to navigate the Radeon driver is to pair a family block here with the corresponding `struct radeon_asic` instance in `radeon_asic.c` and then follow the specific function names into their implementation files.
