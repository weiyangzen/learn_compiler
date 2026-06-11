# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/main.h

Source group: `group-002781-d3a530675995`
Grouped report: `Docs/researches/groups/group-002781-d3a530675995_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/main.h`
Purpose: lightweight shared declarations and inline helpers used across the legacy driver core.  
Important symbols/configuration: padding macro `PAD_BYTES`, frequency/channel converters, rate classification helpers, and prototypes for TSF, SHM, hostflags, dummy transmission, core reset, MAC suspend/enable, and controller restart.  
Dependencies/integration: included by most legacy source files as the small public interface over `b43legacy.h`; padding macro is used in firmware header structs to preserve packed layout.  
Risks/study notes: helpers look trivial but encode assumptions such as 2.4 GHz-only channel mapping and “not CCK means OFDM”; the padding macro is part of on-wire/on-firmware structure layout, so it is ABI-relevant.
