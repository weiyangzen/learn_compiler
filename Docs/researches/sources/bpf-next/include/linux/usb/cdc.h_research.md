# Research: sources/bpf-next/include/linux/usb/cdc.h

Source group: `group-003820-e9cb1968c80b`
Grouped report: `Docs/researches/groups/group-003820-e9cb1968c80b_research.md`

## `sources/bpf-next/include/linux/usb/cdc.h`
Purpose: common CDC helper types and parser API. Important symbols are `CDC_PHONET_MAGIC_NUMBER`, `struct usb_cdc_parsed_header` aggregating discovered functional descriptors, and `cdc_parse_cdc_header()` for populating it from interface extra descriptors. Integration role is shared descriptor parsing across CDC subclasses such as ACM/NCM/MBIM/Phonet/OBEX. Risk: the parser result contains many nullable pointers, so consumers must feature-detect by field presence rather than assume a full descriptor set.
