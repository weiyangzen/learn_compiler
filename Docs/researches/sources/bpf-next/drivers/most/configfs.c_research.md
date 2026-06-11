# Research: sources/bpf-next/drivers/most/configfs.c

Source group: `group-002328-ca76f3eb83f1`
Grouped report: `Docs/researches/groups/group-002328-ca76f3eb83f1_research.md`

## `sources/bpf-next/drivers/most/configfs.c`
- Purpose: configfs control plane for the MOST stack. It lets userspace declare channel configuration and create/remove links between interfaces and MOST components.
- Important symbols/configuration: `struct mdev_link` stores pending link metadata and channel parameters; `set_config_and_add_link()` applies config through `most_set_cfg_*()` helpers and then calls `most_add_link()`. There are configfs attributes for device/channel/component names, direction, datatype, buffer counts/sizes, `packets_per_xact`, `dbr_size`, and the `create_link`/`destroy_link` triggers.
- Integration role: `most_register_configfs_subsys()` exposes subsystem roots keyed by component name (`cdev`, `net`, `video`, `sound`). `most_interface_register_notify()` replays deferred link creation when an interface appears later, so configfs state can predate hardware registration.
- Sound-specific path: `most_sound_make_group()` creates nested groups representing soundcard configurations; `create_card` triggers `most_cfg_complete("sound")`. This makes sound configuration two-stage: link items first, then explicit card finalization.
- Dependencies: built against Linux configfs and the MOST core API in `linux/most.h`; all real work is delegated to exported core helpers like `most_add_link()`, `most_remove_link()`, and `most_cfg_complete()`.
- Risks/study notes: link tracking is global (`mdev_link_list`) and not independently locked here, so it relies on configfs/core serialization. Several short-string paths use `strcpy()` into fixed buffers after validation or static-name selection. More seriously, `most_common_release()` calls `kfree(to_most_common(group->cg_subsys))`, but the visible subsystem objects (`most_cdev`, `most_net`, `most_video`) are static globals, so that release path would be invalid if it ever runs.
