# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_gsc_proxy.c

Source group: `group-001682-9202fd2bc598`
Grouped report: `Docs/researches/groups/group-001682-9202fd2bc598_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_gsc_proxy.c`
- Purpose/integration: Software proxy bridge between GSC and CSME using the Linux component framework plus the MEI GSC proxy interface; it services GSC proxy-init and later HECI2-triggered message relays.
- Key symbols/deps/risks: `proxy_query()` loops query/payload/end messages, `proxy_send_to_gsc()` and `proxy_send_to_csme()` move data across the GGTT-backed channel, and bind/unbind hooks enable or disable HECI2 IRQs. Correctness hinges on `intel_gsc_proxy_header` validation, bounded message sizes, and ordered worker/IRQ/component interaction; a bad proxy exchange can render GSC unusable after load.
