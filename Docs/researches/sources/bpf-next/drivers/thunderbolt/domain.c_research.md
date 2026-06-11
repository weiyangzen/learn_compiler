# Research: sources/bpf-next/drivers/thunderbolt/domain.c

Source group: `group-003369-61f6cca99af7`
Grouped report: `Docs/researches/groups/group-003369-61f6cca99af7_research.md`

## `sources/bpf-next/drivers/thunderbolt/domain.c`
- Purpose: core Thunderbolt “domain” and service-bus management layer; bridges `tb_cm_ops` implementations to Linux device/bus infrastructure.
- Important symbols/config:
  - `tb_bus_type` defines the Thunderbolt bus with `match/probe/remove/shutdown`.
  - Service matching flows through `match_service_id()`, `__tb_service_match()`, `tb_service_match()`.
  - Domain sysfs attributes: `boot_acl`, `deauthorization`, `iommu_dma_protection`, `security`; visibility of `boot_acl` depends on CM support.
  - `tb_domain_alloc()` allocates `struct tb`, ordered workqueue, control channel (`tb_ctl_alloc`), and device object.
  - `tb_domain_add()` starts ctl traffic, calls CM `driver_ready`, publishes the device, starts the CM, and configures runtime PM.
  - `tb_domain_remove()` stops CM and ctl traffic, flushes work, deinitializes CM, unregisters device.
  - Approval/auth helpers: `tb_domain_approve_switch*`, `tb_domain_disapprove_switch()`, `tb_domain_challenge_switch_key()`.
  - Path-disconnect helpers cover PCIe, XDomain, and “disconnect all”.
- Dependencies: Linux device model, runtime PM, bus registration, cryptographic HMAC helpers for secure connect, `tb_ctl`, `tb_xdomain`, `tb_nvm`, ACPI/debugfs init/exit routines.
- Integration role: central lifecycle shell around either firmware CM (`icm.c`) or software CM, plus public sysfs/user-facing policy hooks.
- Risks:
  - `pm_runtime_get_sync()` return values are not checked in the sysfs ACL paths.
  - Many operations are conditional on optional `cm_ops`; unsupported features return `-EPERM`/`-ENOTSUPP`, so callers must branch correctly.
  - Event handling correctness depends on CM callbacks holding consistent topology state under `tb->lock`.
- Study notes: this file is the architectural hub; follow it first to understand how NHI, CM, services, XDomains, and sysfs are stitched together.
