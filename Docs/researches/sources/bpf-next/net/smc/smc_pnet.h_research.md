# Research: sources/bpf-next/net/smc/smc_pnet.h

Source group: `group-004142-eb7ab1801142`
Grouped report: `Docs/researches/groups/group-004142-eb7ab1801142_research.md`

## `sources/bpf-next/net/smc/smc_pnet.h`
- Purpose: public PNET interface for other SMC components.
- Important symbols/configuration: `struct smc_pnettable`, `struct smc_pnetids_ndev`, `struct smc_pnetids_ndev_entry`, and the inline `smc_pnetid_by_dev_port()` wrapper, which compiles to `pnet_id_by_dev_port()` only when `CONFIG_HAVE_PNETID` is enabled.
- Integration/risk/study notes: this header is the coupling point between link/resource selection and netns setup/teardown (`smc_pnet_net_init/exit`). Callers must tolerate `-ENOENT` when hardware PNET support is absent.
