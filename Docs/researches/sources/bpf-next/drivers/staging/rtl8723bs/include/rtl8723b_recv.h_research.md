# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/rtl8723b_recv.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtl8723b_recv.h`
- Purpose/role: 8723B RX descriptor and receive-path declarations. `struct rxreport_8723b` maps hardware RX status words as C bitfields; APIs cover recv-priv init/free, PHY status processing, chip-version read, interface configure, and adapter-info readout.
- Risks/study: C bitfields over hardware descriptors are compiler/endianness sensitive, even though separate LE macro accessors exist elsewhere. Prefer validating against `rtl8723b_xmit.h` descriptor macros and actual packing assumptions before relying on direct struct layout.
