# Research: sources/bpf-next/tools/hv/Makefile

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/hv/Makefile`
- Builds Hyper-V integration daemons `hv_kvp_daemon`, `hv_vss_daemon`, and conditionally `hv_fcopy_uio_daemon` on x86/x86_64, plus installs helper scripts. It uses the shared kernel tools build flow and adds `-Wno-address-of-packed-member`.
- Important configuration: `sbindir`, `libexecdir`, `sharedstatedir`, and `ALL_SCRIPTS` (`hv_get_dhcp_info.sh`, `hv_get_dns_info.sh`, `hv_set_ifconfig.sh`). `install` also ships `lsvmbus`.
- Integration note: this directory mixes long-running daemons with distro-specific shell hooks. ABI dependence is on `linux/hyperv.h` and the user/kernel `/dev/vmbus/*` interfaces.
