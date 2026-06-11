# Research: sources/bpf-next/tools/testing/selftests/net/af_unix/so_peek_off.c

Source group: `group-004639-514618ee4fb8`
Grouped report: `Docs/researches/groups/group-004639-514618ee4fb8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/af_unix/so_peek_off.c`
Tests AF_UNIX `SO_PEEK_OFF` semantics for stream, datagram, and seqpacket sockets. The fixture sets `SO_RCVTIMEO_NEW` and initializes `SO_PEEK_OFF=0`; macros then verify how repeated `MSG_PEEK` advances the internal offset across single-chunk, multi-chunk, blocking, and skb-boundary cases. Integration role is narrow but ABI-sensitive because `SO_PEEK_OFF` behavior differs by socket type, especially around partial peeks and packet boundaries. Risk/study note: the async macro uses forked senders with small sleeps, so timing assumptions are intentional but could make failures noisy.
