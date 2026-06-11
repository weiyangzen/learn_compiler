# Research: sources/bpf-next/drivers/soc/fsl/qe/qe_tdm.c

Source group: `group-003287-407598e20dca`
Grouped report: `Docs/researches/groups/group-003287-407598e20dca_research.md`

## `sources/bpf-next/drivers/soc/fsl/qe/qe_tdm.c`
- QE TDM helper layer: parses TDM-specific DT properties into `ucc_tdm`/`ucc_tdm_info` state and programs SI RAM / SI mode registers for QE UCC TDM channels.
- Important symbols are `ucc_of_parse_tdm()`, `ucc_tdm_init()`, and helpers `set_tdm_framer()` and `set_si_param()`. Key DT-driven config includes sync clock sources, TX/RX timeslot masks, `fsl,tdm-id`, optional internal loopback, framer type (`e1`/`t1`), and `fsl,siram-entry-id`.
- Depends on QE clock-source parsing from `qe.c`, QE SI/UCC register macros from `soc/fsl/qe/qe_tdm.h`, and OF property APIs. Integration role is support code for TDM-capable UCC drivers rather than a standalone device.
- Risks/study notes: supported framer types are only `"e1"` and `"t1"`, and most property parse failures are fatal. SI RAM programming assumes fixed table layouts (`* 32` and `+ 0x200` offsets) and explicit port switch cases 0..3, so hardware variant differences would need separate handling.
