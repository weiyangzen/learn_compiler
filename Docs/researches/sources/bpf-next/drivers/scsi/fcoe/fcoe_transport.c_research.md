# Research: sources/bpf-next/drivers/scsi/fcoe/fcoe_transport.c

Source group: `group-003201-844aa65d2042`
Grouped report: `Docs/researches/groups/group-003201-844aa65d2042_research.md`

## `sources/bpf-next/drivers/scsi/fcoe/fcoe_transport.c`
- Purpose: shared libfcoe transport registry and userspace control surface. It tracks available FCoE transports, maps netdevices to chosen transports, implements module-param create/destroy/enable/disable/show commands, and provides shared helpers like LESB and speed conversion.
- Important symbols/configuration: global registries `fcoe_transports` and `fcoe_netdevs` guarded by `ft_mutex` / `fn_mutex`; module params `debug_logging`, `show`, `create`, `create_vn2vn`, `destroy`, `enable`, `disable`; helpers `fcoe_transport_attach()/detach()`, `fcoe_link_speed_update()`, `fcoe_get_lesb()`, `fcoe_validate_vport_create()`, `fcoe_fc_crc()`, queue/backlog helpers.
- Dependencies/integration: this is the glue between higher-level sysfs/module-param control and transport implementations such as `fcoe_sw_transport` in `fcoe.c`. It also depends on netdevice notifiers to clean up mappings when interfaces disappear.
- Data-path notes: TX helper side provides `fcoe_start_io()`, pending-queue draining, timer retry, and paged CRC/EOF fragment allocation. Control-path side resolves interface names to `net_device`, chooses the first transport whose `.match()` accepts the device, then delegates lifecycle calls.
- Risks/study notes: the mapping layer is independent from actual transport lifetime, so consistency between `fcoe_add_netdev_mapping()` and transport create/destroy callbacks is a key area. `fcoe_link_speed_update()` only checks a subset of ethtool-supported modes explicitly visible here. `fcoe_start_io()` clones before transmit rather than consuming the original skb directly, which matters for ownership reasoning.
