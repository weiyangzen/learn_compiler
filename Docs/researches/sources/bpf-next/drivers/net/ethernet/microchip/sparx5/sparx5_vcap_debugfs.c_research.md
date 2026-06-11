# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_vcap_debugfs.c

Source group: `group-002595-b9e3cf936e62`
Grouped report: `Docs/researches/groups/group-002595-b9e3cf936e62_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_vcap_debugfs.c`
- Purpose: debugfs-facing formatting helpers that expose per-port VCAP lookup selection and sticky status in human-readable form.
- Important symbols: `sparx5_vcap_is0_*_str()`, `sparx5_vcap_*_port_keys()`, `sparx5_vcap_*_port_stickies()`, and exported `sparx5_port_info()`.
- Dependencies: Sparx5 register macros/accessors from `sparx5_main_regs.h` and `sparx5_main.h`, VCAP admin state from `sparx5_vcap_impl.h`, generated names/model from `sparx5_vcap_ag_api.h`.
- Integration role: `sparx5_port_info()` is installed in `sparx5_vcap_ops` and becomes the per-port debug callback for the generic VCAP debugfs layer.
- Risks and study notes: sticky readers are destructive because they immediately write back the read value to clear bits; text mappings must stay synchronized with selector enums/register encodings in `sparx5_vcap_impl.h`; `admin->lookups` drives iteration, so wrong instance metadata would misreport hardware state.
