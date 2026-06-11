# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_debugdump.c

Source group: `group-002606-1f4167e1ddae`
Grouped report: `Docs/researches/groups/group-002606-1f4167e1ddae_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_debugdump.c`
- Purpose: implements ethtool debug dump production from a firmware-provided TLV “dump spec” symbol (`_abi_dump_spec`). Core pieces are the aligned TLV structs, `nfp_traverse_tlvs()`, size calculation via `nfp_net_dump_calculate_size()`, and population via `nfp_net_dump_populate_buffer()`.
- Integration/risk/study notes: depends on runtime symbols, CPP/XPB register access, HWINFO, and firmware names (`nfp_rtsym_*`, `nfp_cpp_read`, `nfp_xpb_readl`, `nfp_hwinfo_*`, `nfp_mip_name`). Main risks are strict binary-layout requirements, big-endian TLV fields, buffer-size accounting, and partial-read error reporting; `nfp_dump_fwname()` copies bytes without explicitly writing the trailing NUL, so consumers should not assume zero-filled padding unless guaranteed elsewhere.
