# Research: sources/bpf-next/drivers/s390/cio/blacklist.c

Source group: `group-003155-d530593f24c0`
Grouped report: `Docs/researches/groups/group-003155-d530593f24c0_research.md`

## `sources/bpf-next/drivers/s390/cio/blacklist.c`
- Purpose: implements `cio_ignore=` kernel/proc blacklisting of ccw subchannels, including range parsing and `/proc/cio_ignore` control.
- Important symbols/config: bitmap storage `bl_dev[ssid][...]`, parser helpers `parse_busid()` / `blacklist_parse_parameters()`, keywords `all`, `ipldev`, `condev`, and proc write commands `add`, `free`, `purge`.
- Dependencies/integration/risks/study notes: integrates with IPL info, console device state, CSS evaluation, and ccw purge helpers; proc seq output collapses contiguous blacklisted ranges. The biggest visible study risk is that cssid is parsed but the blacklist bitmap and `is_blacklisted()` only key on `ssid` and `devno`, so CSSID distinctions appear to be discarded in this code.
