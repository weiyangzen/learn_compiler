# Research: sources/bpf-next/drivers/nvme/host/sysfs.c

Source group: `group-002934-527e96c243ac`
Grouped report: `Docs/researches/groups/group-002934-527e96c243ac_research.md`

## `sources/bpf-next/drivers/nvme/host/sysfs.c`
- Purpose: shared sysfs surface for NVMe controllers, namespaces, and subsystems, including reset/rescan/delete controls, identity attributes, fabrics reconnect tuning, passthrough error logging flags, and optional auth/TLS controls.
- Important symbols/configuration: `nvme_dev_attrs_group`, `nvme_dev_attr_groups`, `nvme_ns_attr_groups`, and `nvme_subsys_attrs_groups` are the exported attribute group entry points; `nvme_dev_attrs_are_visible` and `nvme_ns_attrs_are_visible` gate transport- or feature-specific files.
- Namespace-facing behavior: helpers normalize namespace-head vs per-path devices (`dev_to_ns_head`); identifier attrs expose `wwid`, `uuid`, `nguid`, `eui`, `nsid`, `csi`, metadata size, and `nuse`; `nuse` is refreshed by live identify commands with rate limiting.
- Controller-facing behavior: reset/rescan/delete call into controller lifecycle helpers; string/integer macros expose model/serial/fw rev and fields like `cntlid`, `queue_count`, `sqsize`, `kato`; transport/address/state/quirks are surfaced from `nvme_ctrl` and its ops table.
- Fabrics/auth/TLS knobs: reconnect and loss-timeout attrs mutate `ctrl->opts`; DH-HMAC-CHAP secret attrs can replace parsed keys and trigger re-authentication; TCP TLS attrs expose negotiated/configured key state and can force controller reset after key renegotiation.
- Dependencies/integration role: depends on NVMe core, fabrics, auth, gendisk/sysfs helpers, and optional multipath/TLS config; other transport files attach this common group, and PCI adds an extra transport-specific group in `pci.c`.
- Risks: several writable attrs directly mutate live controller options with minimal synchronization; secret values are readable in plaintext when auth is enabled; `delete_controller` relies on self-removal semantics; `nuse_show` may trigger I/O and can fail instead of returning cached state.
- Study notes: visibility callbacks are as important as show/store methods because they define which ABI nodes exist; watch the distinction between subsystem attrs, controller attrs, namespace-head attrs, and per-path attrs under `CONFIG_NVME_MULTIPATH`.
