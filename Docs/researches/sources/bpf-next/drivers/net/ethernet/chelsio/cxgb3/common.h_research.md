# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/common.h

Source group: `group-002429-712b212ba959`
Grouped report: `Docs/researches/groups/group-002429-712b212ba959_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/common.h`
- Purpose: T3 cross-driver core header defining capabilities, shared structs, helper macros, module interfaces, and major function prototypes.
- Important symbols/configuration: logging macros `CH_ERR/WARN/ALERT/MSG/DBG`; capability and size constants (`MAX_NPORTS`, `RSS_TABLE_SIZE`, `SGE_QSETS`, `SGE_*_PER_SET`); core state structs (`adapter_info`, `mac_stats`, `tp_params`, `sge_params`, `adapter_params`, `link_config`, `mc5`, `mc7`, `cmac`, `cphy`); `struct cphy_ops` contract; MDIO wrappers and `cphy_init()`.
- Dependencies: Linux kernel/net/ethtool/mdio headers, `version.h`, and later `adapter.h`.
- Integration role: the main internal API surface for `cxgb3`. It bridges hardware blocks, PHY/MAC backends, SGE, TP, firmware loading, interrupts, and link control.
- Risks: very broad header with deep coupling; ordering matters because it includes `adapter.h` near the end after defining shared types used there. Any change to common enums/structs is high blast radius.
- Study notes: separate T3 concepts from T1 names carefully. This file is the best map for subsystem boundaries and exported helper routines.
