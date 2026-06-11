# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/filter.h

Source group: `group-002645-df945c291692`
Grouped report: `Docs/researches/groups/group-002645-df945c291692_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/filter.h`
- Purpose: generic filter-spec API shared by the driver. It defines the abstract match model, priorities, flags, encapsulation tags, and convenience initializers/builders that NIC-specific backends convert into hardware entries.
- Important symbols: `enum efx_filter_match_flags` describes supported match dimensions; `enum efx_filter_priority` encodes replacement precedence; `enum efx_filter_flags` distinguishes RX/TX, RSS, scatter, and “override auto” semantics; `struct efx_filter_spec` is the canonical filter description passed into backend code such as `efx_farch_filter_from_gen_spec()`.
- Builder helpers: `efx_filter_init_rx()`, `efx_filter_init_tx()`, `efx_filter_set_ipv4_local()`, `efx_filter_set_ipv4_full()`, `efx_filter_set_eth_local()`, `efx_filter_set_uc_def()`, `efx_filter_set_mc_def()`, and encapsulation getters/setters provide a safe construction path for callers.
- Integration role: `farch.c` converts between `struct efx_filter_spec` and its compact internal `struct efx_farch_filter_spec`, using `match_flags`, queue IDs, priorities, RSS/scatter flags, and MAC/IP/port fields to choose filter table type and hardware encoding.
- Dependencies: standard kernel types plus Ethernet helpers/types (`linux/types.h`, `linux/if_ether.h`, `asm/byteorder.h`); it expects callers to use `memset`, `htons`, and `ether_addr_copy` through inline helpers.
- Risks: the struct uses packed bitfields plus network-byte-order members, so incorrect initialization or missing helper use can produce subtle match bugs; comments note that only some flag combinations are supported per NIC family, so generic callers can still construct specs that a backend rejects with `-EPROTONOSUPPORT`/`-EINVAL`.
- Study notes: this header defines the boundary between device-independent policy and device-specific encoding. When reading filter code, map every hardware-specific rule back to the generic fields here.
