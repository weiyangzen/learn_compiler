# Research: sources/bpf-next/drivers/fwctl/Kconfig

Source group: `group-001304-ca21238ba8ae`
Grouped report: `Docs/researches/groups/group-001304-ca21238ba8ae_research.md`

## `sources/bpf-next/drivers/fwctl/Kconfig`
Purpose: Kconfig entrypoint for the `fwctl` firmware-access framework and its vendor drivers.

Important symbols/configuration: `menuconfig FWCTL` is the core tristate. Sub-options `FWCTL_BNXT`, `FWCTL_MLX5`, and `FWCTL_PDS` each depend on their vendor core driver (`BNXT`, `MLX5_CORE`, `PDS_CORE`) and describe a user-process firmware/debug/configuration access path.

Dependencies/integration: selecting vendor options builds subdirectories under `drivers/fwctl/`. The core is intentionally generic; per-vendor access control and RPC semantics live in the respective `main.c` files.

Risks/study notes: this is a privileged/debug-oriented subsystem; the help text emphasizes mainstream tooling access but not policy details. Capability/lockdown behavior is enforced in code, not Kconfig.
