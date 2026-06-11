# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/selftest.h

Source group: `group-002648-e15d61ea3732`
Grouped report: `Docs/researches/groups/group-002648-e15d61ea3732_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/selftest.h`
Declares the self-test result ABI used by the Siena driver. `struct efx_loopback_self_tests` accumulates per-TXQ loopback counters, while `struct efx_self_tests` stores online results (`phy_alive`, `nvram`, `interrupt`, per-channel eventq results) and offline results (`memory`, `registers`, `phy_ext`, per-loopback-mode stats). The header also exports the loopback RX callback and self-test lifecycle functions. Study note: the result convention is explicit here: `1` success, `-1` failure, `0` not run.
