# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_xsk.h

Source group: `group-002508-7b62f047c7ce`
Grouped report: `Docs/researches/groups/group-002508-7b62f047c7ce_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_xsk.h`
- Purpose: AF_XDP/XSK public interface plus no-op or error stubs when `CONFIG_XDP_SOCKETS` is disabled.
- Important symbols: `PKTS_PER_BATCH`, pool setup, zero-copy Rx/Tx helpers, wakeup entrypoint, cleanup helpers, buffer reallocation, and q-vector IRQ/NAPI helpers.
- Dependencies: `ice_txrx.h`.
- Integration role: exposes exactly the XSK-specific hooks used by the rest of the driver without forcing AF_XDP dependencies into generic code paths.
- Risks: disabled-config stubs often return success-like values (`0` or `false`), so callers must already branch on feature/config support appropriately.
- Study notes: the header mirrors the main operational split in `ice_xsk.c`: pool lifecycle, Rx/Tx datapath, and interrupt/NAPI plumbing.
