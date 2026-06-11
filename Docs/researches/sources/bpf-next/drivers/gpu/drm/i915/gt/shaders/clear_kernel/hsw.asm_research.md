# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/shaders/clear_kernel/hsw.asm

Source group: `group-001682-9202fd2bc598`
Grouped report: `Docs/researches/groups/group-001682-9202fd2bc598_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/shaders/clear_kernel/hsw.asm`
- Purpose/integration: Hand-written Haswell shader kernel used for PAVP buffer clear: it zeroes render-target blocks and scrubs all GRF registers with a caller-supplied word, with optional instrumentation and programmable delay.
- Key symbols/deps/risks: Curbe comments define ABI for offsets, clear word, delay, instrumentation enable, and topology counts; BTI 0/1 define render target vs instrumentation surface layout. The code reads `sr0` to derive slice/HSID/EU/thread slot, updates an instrumentation histogram via media block read/write, emits two 16x16 zero writes, then loops across GRFs; it is highly ISA/platform specific, so branch offsets, message descriptors, and register semantics are brittle ABI.
