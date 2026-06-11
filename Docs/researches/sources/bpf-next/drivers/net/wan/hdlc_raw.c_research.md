# Research: sources/bpf-next/drivers/net/wan/hdlc_raw.c

Source group: `group-002718-08ad87ae22e5`
Grouped report: `Docs/researches/groups/group-002718-08ad87ae22e5_research.md`

## `sources/bpf-next/drivers/net/wan/hdlc_raw.c`
- Purpose: simplest raw IP-in-HDLC protocol binding.
- Important symbols/config: `raw_type_trans()` hardwires inbound protocol to `ETH_P_IP`; `raw_ioctl()` stores `raw_hdlc_proto` settings, defaulting `ENCODING_NRZ` and `PARITY_CRC16_PR1_CCITT`.
- Dependencies: generic HDLC core only.
- Integration role: attaches a raw HDLC protocol state blob, programs the hardware line encoding/parity through `hdlc->attach`, and sets `ARPHRD_RAWHDLC`.
- Risks/study notes: receive classification is unconditional IPv4, so there is no EtherType-like demux. This is the baseline protocol implementation to compare against the richer modules.
