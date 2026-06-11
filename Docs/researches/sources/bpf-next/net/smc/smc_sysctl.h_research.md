# Research: sources/bpf-next/net/smc/smc_sysctl.h

Source group: `group-004142-eb7ab1801142`
Grouped report: `Docs/researches/groups/group-004142-eb7ab1801142_research.md`

## `sources/bpf-next/net/smc/smc_sysctl.h`
- Purpose: public sysctl init/exit declarations with `CONFIG_SYSCTL` stubs.
- Important symbols/configuration: real prototypes when sysctl support is enabled; otherwise inline fallbacks seed a subset of defaults (`autocorking`, link/conn caps, WR counts).
- Integration/risk/study notes: the stub path does not mirror every field that full `smc_sysctl_net_init()` initializes, so any code relying on other defaults must ensure they are set elsewhere.
