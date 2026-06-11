# Research: sources/bcc/examples/networking/tcp_mon_block/src/tcp_mon_block.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/tcp_mon_block/src/tcp_mon_block.py`
- Purpose: control plane for the in-process firewall example: loads config, resolves allowed hosts, attaches kprobe/tc programs, and prints blocked/verbose events.
- Key symbols/config: `parse_address()` normalizes URL/IP entries, `create_bpf_allow_list()` populates `allow_list` and `pid_list`, `create_tc()` ensures `clsact`, and verbose mode source-rewrites the BPF text.
- Integration/risk/study notes: tightly couples JSON config to BPF maps; visible issue: literal `#define` lines appear in Python source near TC parent comments, which is invalid Python syntax as shown.
