# Research: sources/bpf-next/include/linux/mfd/altera-sysmgr.h

Source group: `group-003773-cd2a25db241a`
Grouped report: `Docs/researches/groups/group-003773-cd2a25db241a_research.md`

## `sources/bpf-next/include/linux/mfd/altera-sysmgr.h`
Purpose: small helper interface for obtaining an Altera system-manager `regmap` from device-tree phandles.

Important symbols/configuration:
- `altr_sysmgr_regmap_lookup_by_phandle(struct device_node *np, const char *property)` is the sole exported API.
- If `CONFIG_MFD_ALTERA_SYSMGR` is disabled, the inline fallback returns `ERR_PTR(-ENOTSUPP)`.

Dependencies/integration:
- Depends on `err.h`, `errno.h`, and Stratix10 SMC firmware header.
- Integrates DT consumers with a system-manager MFD/provider.

Risks:
- Consumers must treat the return as an `ERR_PTR`, not `NULL`.
- This header exposes no register definitions; it is purely a lookup bridge.

Study notes:
- Compared with `ab8500-sysctrl.h`, the disabled-config stub here is safer because it returns an error pointer rather than success.
