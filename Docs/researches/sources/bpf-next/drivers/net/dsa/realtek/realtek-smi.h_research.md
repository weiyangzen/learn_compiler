# Research: sources/bpf-next/drivers/net/dsa/realtek/realtek-smi.h

Source group: `group-002374-c6a3426d862a`
Grouped report: `Docs/researches/groups/group-002374-c6a3426d862a_research.md`

## `sources/bpf-next/drivers/net/dsa/realtek/realtek-smi.h`
Purpose: transport-availability shim for SMI-backed Realtek support.

- Important symbols: `realtek_smi_driver_register/unregister`, `realtek_smi_probe/remove/shutdown`.
- Configuration: stubs compile away platform transport support when `CONFIG_NET_DSA_REALTEK_SMI` is disabled.
- Integration role: lets higher layers register SMI drivers conditionally without local `#ifdef`s.
- Risks: none significant.
- Study notes: mirrors `realtek-mdio.h`.
