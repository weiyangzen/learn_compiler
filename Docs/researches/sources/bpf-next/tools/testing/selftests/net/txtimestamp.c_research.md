# Research: sources/bpf-next/tools/testing/selftests/net/txtimestamp.c

Source group: `group-004657-68843fe0cda8`
Grouped report: `Docs/researches/groups/group-004657-68843fe0cda8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/txtimestamp.c`
- Purpose: command-line test program for transmit timestamping on TCP/UDP/RAW/PF_PACKET over IPv4/IPv6, validating SCHED/SND/ACK timing and keys.
- Important symbols/config: many global `cfg_*` knobs; `do_test`, `recv_errmsg`, `__recv_errmsg_cmsg`, `print_timestamp`, `validate_key`, `validate_timestamp`; supports cmsg-based timestamp requests and `SCM_TS_OPT_ID`.
- Dependencies/integration: errqueue (`MSG_ERRQUEUE`), `SO_TIMESTAMPING`, poll/epoll, raw header construction, optional listener mode used by `txtimestamp.sh`.
- Risks/study notes: heavy global state and text output parsing assumptions; option parser has surprising `case 'E'` fallthrough into `'F'`; raw/PF_PACKET modes manually craft headers and checksum fields.
