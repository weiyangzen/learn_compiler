# Research: sources/bpf-next/include/soc/fsl/qe/qe_tdm.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/soc/fsl/qe/qe_tdm.h`
Specialized QE TDM support header. It defines SI RAM entry encodings, SI mode-register fields, enums for TX/RX timeslot, T1/E1 framing, internal loopback vs normal mode, and the configuration/state structs `si_mode_info`, `ucc_tdm_info`, and `ucc_tdm`. Public APIs are `ucc_of_parse_tdm()` and `ucc_tdm_init()`.

It depends on QE/UCC/UCC-fast headers. Integration role is configuring UCC fast ports for TDM over SI/TDM timeslots. Risks are timeslot-mask correctness and the coordination between SI RAM, sync routing, and UCC fast settings. Study note: this header sits above raw QE registers but below any telephony/audio subsystem policy.
