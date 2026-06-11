# Research: sources/bpf-next/net/xfrm/xfrm_ipcomp.c

Source group: `group-004159-efb8953afefa`
Grouped report: `Docs/researches/groups/group-004159-efb8953afefa_research.md`

## `sources/bpf-next/net/xfrm/xfrm_ipcomp.c`
- Purpose: implements IPComp compression/decompression for XFRM using async compression (`acomp`) and page-backed scatterlists.
- Important symbols: per-SKB cb `ipcomp_skb_cb`; state `ipcomp_data`; request builder `ipcomp_setup_req`; completion helpers `ipcomp_post_acomp`, `ipcomp_input_done2`, `ipcomp_output_done2`; exported datapath `ipcomp_input`, `ipcomp_output`, lifecycle `ipcomp_init_state`, `ipcomp_destroy`.
- Dependencies: uses crypto acomp API, `xfrm_state`, algorithm lookup via `xfrm_calg_get_byname`, and async resume into `xfrm_input_resume` / `xfrm_output_resume`.
- Integration role: plugs into transform-specific `x->type` handlers for the IPComp protocol and manages scratch output pages/frags around compression and decompression.
- Risks: async completion and SKB fragment rebuilding are delicate; decompressed data is appended as frags and truesize is adjusted; IPComp is rejected with encapsulation and requires a valid compression algorithm.
- Study notes: threshold behavior comes from algorithm descriptors, not from this file; follow `ipcomp_setup_req` to see how linearization/COW choices affect scatterlist shape.
