# Research: sources/bpf-next/net/ipv4/ipconfig.c

Source group: `group-004066-f532e8c28a43`
Grouped report: `Docs/researches/groups/group-004066-f532e8c28a43_research.md`

## `sources/bpf-next/net/ipv4/ipconfig.c`
- Purpose: early-boot IPv4 autoconfiguration for root-on-network scenarios. It brings up candidate interfaces, waits for carrier, runs DHCP/BOOTP/RARP, parses kernel command-line overrides, configures interface addresses/routes, and exposes results via `/proc`.
- Important symbols: global `ic_*` state holds selected addresses, protocol flags, nameservers/NTP servers, and device choice; `ic_open_devs()`/`ic_close_devs()` manage boot-time device bring-up/teardown; `ic_dynamic()` drives retry/backoff and protocol selection; `ic_bootp_send_if()` / `ic_bootp_recv()` implement raw DHCP/BOOTP packet construction/parsing; `ic_rarp_send_if()` / `ic_rarp_recv()` do RARP; `ip_auto_config()` is the late init entrypoint; `ip_auto_config_setup()` parses `ip=` / `nfsaddrs=` boot parameters.
- Dependencies/configuration: heavily gated by build options `CONFIG_IP_PNP_DHCP`, `CONFIG_IP_PNP_BOOTP`, `CONFIG_IP_PNP_RARP`, `CONFIG_ROOT_NFS`, `CONFIG_CIFS_ROOT`, `CONFIG_PROC_FS`. It uses low-level netdevice, route ioctls, packet handlers, procfs, and early init helpers like `wait_for_device_probe()`.
- Integration role: this is boot-time infrastructure, not normal runtime socket/tunnel code. It bridges kernel command line, firmware/manual settings, L2 broadcast packet exchange, and final network device/route configuration needed before userspace or remote root mount.
- Risks: operates during early boot with global mutable state and minimal concurrency assumptions; protocol parsing is intentionally manual/raw, so malformed packet handling matters; retry loops can be effectively infinite for NFS/CIFS root; command-line parsing mutates strings in place and overloads positional fields.
- Study notes: start with `ip_auto_config()` to understand the full state machine, then inspect `ic_dynamic()` and the BOOTP packet format/parsers; note the fallback semantics where the BOOTP/DHCP server can become the first nameserver; `/proc/net/pnp` and `/proc/net/ipconfig/ntp_servers` are the only visible runtime surfaces shown here.
