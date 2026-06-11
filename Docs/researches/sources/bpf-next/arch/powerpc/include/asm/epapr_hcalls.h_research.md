# Research: sources/bpf-next/arch/powerpc/include/asm/epapr_hcalls.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/epapr_hcalls.h`
Purpose: inline C wrappers for ePAPR hypercalls plus a generic raw hypercall helper. It exposes interrupt controller, byte channel, doorbell, idle, and general-purpose paravirt call interfaces.
Key symbols/config: clobber macros `EV_HCALL_CLOBBERS*`, `epapr_paravirt_enabled`, `epapr_hypercall_start[]`, wrappers like `ev_int_*`, `ev_byte_channel_*`, `ev_doorbell_send`, `ev_idle`, and generic `epapr_hypercall{0..4}`.
Integration/risk/study: Register conventions and clobber lists are the core correctness issue. Buffer wrappers explicitly move 16-byte chunks through registers and use big-endian conversions, which is easy to miss.
