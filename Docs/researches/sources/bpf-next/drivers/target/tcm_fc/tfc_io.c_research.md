# Research: sources/bpf-next/drivers/target/tcm_fc/tfc_io.c

Source group: `group-003360-44bf9d4a414e`
Grouped report: `Docs/researches/groups/group-003360-44bf9d4a414e_research.md`

## `sources/bpf-next/drivers/target/tcm_fc/tfc_io.c`
- Purpose: implements FC data movement for reads and writes plus hardware-offload cleanup.
- Important symbols/config: `ft_queue_data_in()` fragments SCSI read data into FC frames, with optional LSO and skb page frags; `ft_recv_write_data()` copies incoming write payload into target SG buffers or handles DDP-offloaded completion; `ft_invl_hw_context()` invalidates DDP state.
- Dependencies: uses libfc frame/sequence APIs, target core execution (`target_execute_cmd`), and scatterlist/page mapping helpers.
- Integration role: this is the FC transport data plane connecting target core buffer ownership with FC frame payloads.
- Risks: several paths depend on frame control bits (`REL_OFF`, `SEQ_INIT`) and exact payload accounting; DDP/offload paths are particularly fragile because payload may bypass software copies and require explicit hardware invalidation on error or completion.
- Study notes: understand two modes separately: normal software copy path versus DDP path. `ft_queue_data_in()` also immediately falls through to `ft_queue_status()` after Data-In, which is important for response ordering.
