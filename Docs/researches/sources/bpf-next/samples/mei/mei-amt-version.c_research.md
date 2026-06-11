# Research: sources/bpf-next/samples/mei/mei-amt-version.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/mei/mei-amt-version.c`
- Purpose: userspace client that connects to the Intel AMT host interface over MEI and requests code-version information.
- Key symbols: low-level `struct mei` plus `mei_init/send/recv`; AMT protocol structs (`amt_host_if_msg_header`, `amt_host_if_resp_header`, `amt_code_versions`); `amt_host_if_call()` sends `CODE_VERSION_REQ` and validates the reply; `amt_get_code_versions()` copies and prints version strings.
- Dependencies/integration: depends on `linux/mei.h`, `IOCTL_MEI_CONNECT_CLIENT`, and AMT GUID `MEI_IAMTHIF`.
- Risks/study notes: `mei_recv_msg()` computes `tv.tv_usec = (timeout % 1000) * 1000000`, which looks off by a factor of 1000 for millisecond conversion; response validation is strict about lengths, command IDs, and string termination, making this a good protocol-study sample.
