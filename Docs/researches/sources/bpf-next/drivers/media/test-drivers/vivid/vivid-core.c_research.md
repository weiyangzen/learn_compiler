# Research: sources/bpf-next/drivers/media/test-drivers/vivid/vivid-core.c

Source group: `group-002236-23487267c2c7`
Grouped report: `Docs/researches/groups/group-002236-23487267c2c7_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-core.c`
- Purpose: VIVID’s main orchestrator. It defines module parameters, dispatching ioctls/fops, feature detection, queue/device creation, per-instance topology, control-menu workqueues, CEC hookup, and module/platform probe/remove/init/exit.
- Important symbols/config: large parameter surface such as `n_devs`, `node_types`, `input_types`, `output_types`, allocator/request/cache modes; central functions `vivid_create_instance`, `vivid_create_queues`, `vivid_create_devnodes`, `vivid_probe`, `vivid_remove`, `vivid_init`; global routing/menu state like `vivid_ctrl_hdmi_to_output_*` and work handlers.
- Dependencies/integration/risk: depends on nearly every vivid subsystem plus vb2, V4L2 core, media controller, TPG/font, CEC, framebuffer, and platform-device support. Visible risk: `vivid_init()` has an error path that calls `platform_driver_register(&vivid_pdrv)` where an unregister call appears intended, which looks like a real cleanup bug; more broadly, the combinatorial feature matrix means the ioctl-disabling and topology-detection logic is a key area to study for misconfiguration edge cases.
