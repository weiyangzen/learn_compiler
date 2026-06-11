# Research: sources/bpf-next/tools/testing/selftests/bpf/test_lirc_mode2_user.c

Source group: `group-004603-0a7561217914`
Grouped report: `Docs/researches/groups/group-004603-0a7561217914_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_lirc_mode2_user.c`
- **Purpose:** Userspace functional test for a `BPF_PROG_TYPE_LIRC_MODE2` decoder program.
- **Key symbols/config:** Loads `test_lirc_mode2_kern.bpf.o`, attaches to lirc fd, sends two synthetic IR words, polls input events for decoded `MSC_SCAN` and `REL_Y`, and tests attach/query/detach behavior.
- **Dependencies/integration/risk notes:** Depends on rc-loopback, corresponding input device, and libbpf test loader helpers. It validates both event decoding and control-plane APIs (`bpf_prog_query`, `bpf_prog_attach`, `bpf_prog_detach2`).
