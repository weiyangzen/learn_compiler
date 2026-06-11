# Research: sources/bpf-next/drivers/s390/block/dasd_devmap.c

Source group: `group-003151-74af66305604`
Grouped report: `Docs/researches/groups/group-003151-74af66305604_research.md`

## `sources/bpf-next/drivers/s390/block/dasd_devmap.c`

Purpose: DASD device mapping, boot/module parameter parsing, sysfs exposure, feature persistence, device object lifetime management, per-path sysfs objects, and copy-relation (PPRC) configuration.

Important symbols/configuration:
- `struct dasd_devmap`: maps bus ID to `devindex`, feature bits, live `struct dasd_device *`, optional copy relation, and `aq_mask`.
- Global configuration: `dasd_probeonly`, `dasd_autodetect`, `dasd_nopav`, `dasd_nofcx`, `dasd_page_cache`.
- Parameter parsing path: `dasd_parse`, `dasd_parse_keyword`, `dasd_parse_range`, `dasd_busid`, `dasd_feature_list`.
- Mapping/lifetime: `dasd_add_busid`, `dasd_find_busid`, `dasd_create_device`, `dasd_delete_device`, `dasd_device_from_cdev`, `dasd_device_from_devindex`.
- Copy relation support: `dasd_devmap_set_device_copy_relation`, `dasd_devmap_check_copy_relation`, `dasd_copy_pair_store/show`, `dasd_copy_role_show`.
- Sysfs attributes cover readonly/failfast/ERP logging/PAV/timeout/path tuning/reservation/copy-pair/autoquiesce/etc.
- Path kobjects: `dasd_path_create_kobj`, `dasd_path_create_kobjects`, `dasd_path_remove_kobjects`.

Dependencies:
- DASD core helpers from `dasd_int.h`.
- Machine/boot context via `ipl_info`, `machine_is_vm`.
- Block layer and generic device/sysfs APIs.
- Discipline hooks for `get_uid`, `pprc_status`, `pprc_enabled`, `reset_path`, `hpf_enabled`, pool/capacity/host access queries.

Integration role:
- This is the central persistence/control plane for DASD devices: it remembers requested features before a device exists, binds them to live devices at probe time, and exposes mutable runtime configuration through sysfs.
- It also manages extra topology-related state not intrinsic to the low-level device, especially PPRC copy-pair relationships and per-path sysfs objects.
- ERP/path handling in other files consumes device feature bits configured here, e.g. `DASD_FEATURE_ERPLOG`, `FAILFAST`, `PATH_AUTODISABLE`.

Risks:
- `dasd_devmap_lock` serializes many unrelated concerns: hash lookup, feature mutation, copy-relation state, and gendisk backpointers.
- Copy-relation validation is defensive but intricate; it cross-checks all participating devices’ PPRC status to prevent misrouted I/O.
- Some sysfs stores change device behavior only when offline (`use_diag`, `raw_track_access`); callers need to respect these state constraints.
- `dasd_delete_device()` waits for refcount to reach zero after dropping three references; leaks elsewhere would stall deletion.
- Parameter parsing accepts both devno and busid syntaxes plus keywords; errors are mostly late parse-time warnings/`-EINVAL`.

Study notes:
- The file splits cleanly into: boot parsing, devmap hash/lifecycle, copy relations, sysfs, and path kobject management.
- Feature propagation pattern is consistent: store in `devmap->features`, mirror to `device->features` if the device exists.
- Copy-pair support is not just a label; it validates live storage-server status before linking the device into a relation.
