# Research: sources/bcc/examples/networking/dns_matching/dns_matching.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/dns_matching/dns_matching.py`
- Purpose: front-end that loads the DNS filter, encodes domain names into DNS wire format, seeds the BPF map, and prints matched packets after parsing them in user space.
- Key symbols/config: `encode_dns()`, `add_cache_entry()`, argparse for `--interface` and `--domains`, raw-socket attach, `dnslib.DNSRecord.parse(payload)` for display.
- Integration/risk/study notes: map encoding is the crucial ABI bridge to `dns_matching.c`; blocking `os.read()` and raw packet parsing assume root privileges and Ethernet/IPv4/UDP framing.
