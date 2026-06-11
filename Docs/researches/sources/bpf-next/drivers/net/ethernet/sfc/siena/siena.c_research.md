# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/siena.c

Source group: `group-002648-e15d61ea3732`
Grouped report: `Docs/researches/groups/group-002648-e15d61ea3732_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/siena.c`
Defines Siena-family hardware personality and populates `siena_a0_nic_type`, the main vtable that binds probe/init/remove, reset, TX/RX/event ops, stats, WoL, SR-IOV, MCDI transport, PTP, MTD, and self-test hooks. Important pieces include `siena_test_chip()` for register testing across resets, `siena_probe_nic()` / `siena_init_nic()` for resource setup and RSS configuration, the stats description/update pipeline, and WoL/MCDI shared-memory accessors. Dependencies are extensive: farch register layout, MCDI commands, PTP helpers, optional `CONFIG_EEH`, `CONFIG_SFC_SIENA_MTD`, and `CONFIG_SFC_SIENA_SRIOV`. Risks are reset/probe ordering sensitivity, firmware-version fallback paths (for example PTP mode downgrade and `siena_check_caps()` always returning 0 because Siena lacks `GET_CAPABILITIES`), and stats consistency depending on generation markers in DMA memory.
