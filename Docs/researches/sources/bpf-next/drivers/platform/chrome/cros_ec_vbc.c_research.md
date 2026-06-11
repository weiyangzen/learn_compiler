# Research: sources/bpf-next/drivers/platform/chrome/cros_ec_vbc.c

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_ec_vbc.c`
- Purpose: exposes ChromeOS vboot context NVRAM to userspace through a sysfs binary attribute.
- Important symbols: `vboot_context_read()` sends `EC_CMD_VBNV_CONTEXT` with `EC_VBNV_CONTEXT_OP_READ`; `vboot_context_write()` sends `..._OP_WRITE`; `BIN_ATTR_RW(vboot_context, 16)` publishes a fixed-size 16-byte blob under sysfs group `vbc`.
- Dependencies/config: depends on parent `cros_ec_dev`/`cros_ec_device` and EC command definitions from `cros_ec_commands.h`; uses `cros_ec_cmd_xfer_status()`.
- Integration role: small platform child driver that adds/removes a sysfs group on the EC class device rather than on its own platform device.
- Risks: write path ignores `pos` and requires exact 16-byte writes; read path always returns full response size regardless of `count`/`pos`, so behavior relies on bin_attribute/sysfs conventions; kmalloc payload sizing is hand-managed.
- Study notes: the driver is mostly ABI glue; the key interface is the `vbc/vboot_context` sysfs binary file and the fixed EC command versioning.
