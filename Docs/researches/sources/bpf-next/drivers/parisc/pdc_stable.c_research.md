# Research: sources/bpf-next/drivers/parisc/pdc_stable.c

Source group: `group-002943-7a6f813ed82c`
Grouped report: `Docs/researches/groups/group-002943-7a6f813ed82c_research.md`

## `sources/bpf-next/drivers/parisc/pdc_stable.c`
- Purpose: sysfs interface for PA-RISC PDC stable storage, including boot paths, flags, OS ID, and OS-dependent storage regions.
- Important symbols/config:
  `struct pdcspath_entry` models one stable-storage path slot with cached `pdc_module_path`, device resolution, lock, and kobject.
  `pdcspath_fetch()` reads a path from firmware and resolves it to a Linux device.
  `pdcspath_store()` writes modified path data back to firmware.
  `pdcspath_hwpath_*` and `pdcspath_layer_*` expose editable path and layer attributes.
  `pdcs_auto_*`, `pdcs_osdep*_*`, `pdcs_fastsize_read()`, etc. back the root `/sys/firmware/stable` attributes.
  `pdc_stable_init()` creates `/sys/firmware/stable` and `stable/paths/*`.
- Dependencies:
  PDC stable-storage read/write APIs, hardware-path conversion helpers, sysfs/kobject/kset infrastructure, capability checks.
- Integration role: persistent firmware configuration surface for boot path selection and firmware-owned state, surfaced to userspace as sysfs.
- Risks:
  writes go straight to firmware stable storage and can corrupt boot settings;
  parsing is permissive, especially for `layer` writes;
  lock coverage is manual and mixed with sysfs link manipulation;
  capability gates exist, but many reads still trigger firmware access.
- Study notes:
  primary path stores the autoboot/autosearch/timer flags;
  `ready` state has three meanings: unread, cached, and kobject-registered;
  OS-dependent writes are only allowed when `pdcs_osid == OS_ID_LINUX`.
