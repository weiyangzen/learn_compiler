# Research: sources/binutils-gdb/gas/testsuite/gas/arm/armv8-a+crypto.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8-a+crypto.s`
Purpose: ARMv8-A Crypto extension coverage in ARM and Thumb. Important symbols/config: `vmull.p64`, AES (`aese/aesd/aesmc/aesimc`), SHA1/SHA256 ops on multiple q-registers. Dependencies: crypto extension opcode tables across both states. Integration role: acceptance corpus for cryptographic SIMD instructions. Risks/study: register variety mainly ensures full field encoding coverage.
