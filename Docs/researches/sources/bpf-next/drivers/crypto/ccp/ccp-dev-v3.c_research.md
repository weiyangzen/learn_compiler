# Research: sources/bpf-next/drivers/crypto/ccp/ccp-dev-v3.c

Source group: `group-001229-cbda9783449b`
Grouped report: `Docs/researches/groups/group-001229-cbda9783449b_research.md`

## `sources/bpf-next/drivers/crypto/ccp/ccp-dev-v3.c`
Purpose: hardware-specific command formatting, interrupt handling, and init/destroy for CCP v3. Important symbols: KSB allocator/free, `ccp_do_cmd()`, per-engine `ccp_perform_*`, IRQ/tasklet handlers, `ccp_init()/ccp_destroy()`, exported `ccpv3*` vdata. Dependencies: register macros from `ccp-dev.h`, shared queue thread model from `ccp-dev.c`, SP IRQ helpers, DMA pool/RNG/DMAengine registration. Integration role: translates generic `struct ccp_op` into v3 REQ register writes and manages v3 queue resources and interrupts. Risks/study notes: command submission is register-sequenced and protected by `req_mutex`; queue free-slot accounting is partly cached and reset on completion; error cleanup deletes queue jobs via hardware registers.
