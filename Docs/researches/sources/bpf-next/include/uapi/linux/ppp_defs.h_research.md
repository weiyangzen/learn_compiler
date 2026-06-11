# Research: sources/bpf-next/include/uapi/linux/ppp_defs.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/ppp_defs.h`
- Purpose/integration: core PPP frame/protocol definitions plus statistics and idle-time structs shared with the PPP ioctl layer.
- Key symbols/deps: defines frame helpers (`PPP_ADDRESS`, `PPP_PROTOCOL`), protocol numbers (`PPP_IP`, `PPP_LCP`, etc.), `ext_accm`, `enum NPmode`, stats structs (`pppstat`, `vjstat`, `compstat`, `ppp_stats`, `ppp_comp_stats`), and idle structs.
- Risks/study notes: protocol constants include a deliberate alias (`PPP_CCP` and `PPP_MPLSCP` both `0x80fd`) visible in this subset; time structs explicitly expose 32-bit and 64-bit compatibility forms.
