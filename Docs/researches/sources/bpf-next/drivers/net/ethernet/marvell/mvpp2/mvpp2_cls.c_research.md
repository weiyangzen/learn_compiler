# Research: sources/bpf-next/drivers/net/ethernet/marvell/mvpp2/mvpp2_cls.c

Source group: `group-002528-a6e8a8719d90`
Grouped report: `Docs/researches/groups/group-002528-a6e8a8719d90_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/mvpp2/mvpp2_cls.c`
- Purpose: implements classifier and RSS programming for PPv2, including default flow templates, lookup/flow table accessors, C2 TCAM programming, ethtool RX flow steering, and RSS context management.
- Important symbols: the static `cls_flows[]` table is the core model, enumerating many packet variants (IPv4/IPv6, TCP/UDP, fragmented/non-fragmented, tagged/untagged) with supported HEK hash fields and parser result-info matches. `mvpp2_cls_init()` clears and initializes classifier hardware; `mvpp22_port_rss_init()` creates the default RSS table and default hash policies.
- Flow programming: `mvpp2_cls_flow_read/write()` and `mvpp2_cls_lookup_read/write()` manipulate classifier tables; `mvpp2_cls_c2_read/write()` manipulate the C2 TCAM/action RAM. Helper setters encode HEK fields, engine choice (`C2`, `C3HA`, `C3HB`), port selection, LU type, and priorities.
- Ethtool integration: `mvpp2_ethtool_rxfh_set/get()` map ethtool hash field flags to hardware HEK options; `mvpp2_ethtool_cls_rule_ins/get/del()` translate ethtool flow specs into C2 TCAM rules plus flow-table glue entries, with only queue/drop actions and limited key support.
- RSS context lifecycle: `mvpp22_rss_context_create()`, `mvpp22_port_rss_ctx_create/delete()`, and `*_indir_set/get()` manage up to `MVPP22_N_RSS_TABLES` hardware tables. `mvpp22_rxfh_indir()` derives queue mappings with CPU-awareness.
- Dependencies: `mvpp2.h`, `mvpp2_cls.h`, `mvpp2_prs.h`, ethtool flow APIs, generic flow dissector/action helpers, and the low-level `mvpp2_read/write()` MMIO helpers defined elsewhere.
- Risks: classifier state is heavily encoded by macros and table indices, so off-by-one/index-range mistakes would misroute traffic. RFS support is deliberately narrow: only some dissector keys, only C2, only up to 64 bits of match material, and no combined RSS-context-plus-queue-offset action. `mvpp22_rxfh_indir()` assumes `port->nrxqs / num_possible_cpus()` is meaningful.
- Study notes: read in layers: `cls_flows[]` model first, then table accessor helpers, then initialization (`mvpp2_cls_init`/`mvpp2_cls_port_config`), then RSS config, then ethtool rule insertion/removal. Much of the file is translating Linux flow abstractions into Marvell-specific HEK/C2 encodings.
