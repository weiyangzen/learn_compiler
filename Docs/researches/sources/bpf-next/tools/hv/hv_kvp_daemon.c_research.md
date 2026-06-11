# Research: sources/bpf-next/tools/hv/hv_kvp_daemon.c

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/hv/hv_kvp_daemon.c`
- Main Hyper-V KVP daemon. It registers with `/dev/vmbus/hv_kvp`, maintains on-disk KVP pools under `/var/lib/hyperv/.kvp_pool_*`, serves get/set/delete/enumerate requests, and handles IP-info exchange by translating Hyper-V structures to local network config.
- Important symbols: `struct kvp_record`, `struct kvp_file_state`, `kvp_file_init()`, `kvp_key_add_or_modify()`, `kvp_get_ip_info()`, `kvp_set_ip_info()`, `kvp_get_os_info()`, and the KVP op switch in `main()`. Dependencies span `linux/hyperv.h`, `/sys/class/net`, `/etc/os-release`, helper scripts in `KVP_SCRIPTS_PATH`, `getifaddrs()`, and `/dev/vmbus/hv_kvp`.
- Risks/study notes: this file is both protocol engine and distro integration layer, so it is the most stateful component here. Several paths shell out via `popen()/system()`, making behavior highly environment-specific; the pool file format is raw binary `struct kvp_record` arrays, so struct layout compatibility matters.
