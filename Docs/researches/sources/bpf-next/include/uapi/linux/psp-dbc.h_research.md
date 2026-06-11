# Research: sources/bpf-next/include/uapi/linux/psp-dbc.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/psp-dbc.h`
- Purpose/integration: ioctl ABI for AMD Dynamic Boost Control commands mediated by the PSP.
- Key symbols/deps: depends on `linux/types.h`; defines fixed-size packed request structs (`dbc_user_nonce`, `dbc_user_setuid`, `dbc_user_param`), ioctl family `DBCIOCNONCE`/`DBCIOCUID`/`DBCIOCPARAM`, and `enum dbc_cmd_msg` parameter IDs.
- Risks/study notes: all visible structs are `__packed`, so user/kernel code must not assume natural alignment; comments define a stateful authenticated workflow where nonce, UID registration, and signed parameter access must occur in sequence.
