# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_vcap_debugfs.h

Source group: `group-002595-b9e3cf936e62`
Grouped report: `Docs/researches/groups/group-002595-b9e3cf936e62_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_vcap_debugfs.h`
- Purpose: public wrapper for the Sparx5-specific debugfs port-info callback.
- Important symbols: conditional prototype for `sparx5_port_info()` and the `CONFIG_DEBUG_FS` inline stub returning `0`.
- Dependencies: `linux/netdevice.h`, `vcap_api.h`, `vcap_api_client.h`.
- Integration role: allows the main VCAP implementation to unconditionally wire `.port_info = sparx5_port_info` while compiling away functionality when debugfs is disabled.
- Risks and study notes: the non-debug build silently no-ops, so callers cannot distinguish “debugfs disabled” from “no port info needed” via return code.
