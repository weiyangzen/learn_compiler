# Research: sources/bpf-next/drivers/net/netdevsim/macsec.c

Source group: `group-002690-6b5b05f9d2fd`
Grouped report: `Docs/researches/groups/group-002690-6b5b05f9d2fd_research.md`

## `sources/bpf-next/drivers/net/netdevsim/macsec.c`
Implements a lightweight MACsec control-plane simulator: it records SecY/RXSC presence and accepts RXSA/TXSA operations after lookup validation, but does not model data-path crypto or per-SA storage. Important symbols are fixed-size tables in `nsim_macsec`, helper lookups `nsim_macsec_find_secy()` / `nsim_macsec_find_rxsc()`, and the exported `macsec_ops` table installed by `nsim_macsec_init()`. It depends on the kernel MACsec API and the shared netdevsim structs. Risks/study notes: limits are tiny (`NSIM_MACSEC_MAX_SECY_COUNT` 3, `NSIM_MACSEC_MAX_RXSC_COUNT` 1), RXSA/TXSA handlers mostly validate existence and log, so behavior is oriented to control-path testing rather than complete emulation.
