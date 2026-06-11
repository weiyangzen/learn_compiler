# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_vcap_impl.c

Source group: `group-002595-b9e3cf936e62`
Grouped report: `Docs/researches/groups/group-002595-b9e3cf936e62_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_vcap_impl.c`
- Purpose: Sparx5 hardware backend for the generic VCAP library; it allocates VCAP instances, maps hardware blocks, selects port keysets, validates rules, and performs cache/read/write/update/move operations.
- Important symbols: `sparx5_vcap_inst_cfg[]`; `sparx5_vcap_ops`; keyset discovery/setters such as `sparx5_vcap_get_port_keyset()`, `sparx5_vcap_set_port_keyset()`; hardware cache helpers `sparx5_vcap_*_cache_{read,write}`; lifecycle entrypoints `sparx5_vcap_init()` / `sparx5_vcap_deinit()`.
- Dependencies: generic VCAP debugfs/API headers, Sparx5 register model and core structs, generated Sparx5 VCAP model, Sparx5 debugfs callback module.
- Integration role: this is the main bridge from portable rule logic to Sparx5 register programming. It uses generated metadata for field layouts and the register macros for actual hardware I/O.
- Risks: `sparx5_vcap_init()` returns immediately on mid-loop allocation failure without freeing earlier admins/control state; `sparx5_vcap_validate_keyset()` returns `-ENOENT` through an enum-typed API; several keyset-to-port-selector mappers default to broad fallbacks like `MAC_ETYPE` or `NORMAL_7TUPLE`, which can hide unsupported cases.
- Study notes: ingress rule defaults always inject port mask plus `LOOKUP_FIRST_IS`; cache writes use `key & mask` plus inverted mask register writes to avoid “match-off”; counter access differs by block (`ANA_ACL_CNT_A/B`, `XQS_CNT`, `EACL_ES2_CNT`), so ES0/IS2/ES2 are materially different despite shared abstractions.
