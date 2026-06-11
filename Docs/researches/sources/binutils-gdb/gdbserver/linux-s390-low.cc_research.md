# Research: sources/binutils-gdb/gdbserver/linux-s390-low.cc

Source group: `group-000408-15fd13277b37`
Grouped report: `Docs/researches/groups/group-000408-15fd13277b37_research.md`

## `sources/binutils-gdb/gdbserver/linux-s390-low.cc`
- Purpose: Full Linux S/390 `gdbserver` backend for both 31-bit and 64-bit modes. It chooses target descriptions from HWCAP/regset probes, marshals mixed-width ptrace registers, supports tracepoints/fast tracepoints, and provides separate bytecode emitters for s390 and s390x.
- Important symbols/config:
  - `s390_target` implements register transfer, breakpoint handling, TLS/thread area lookup, fast tracepoint installation, bytecode emission, and IPA tdesc indexing.
  - `s390_regmap` and `s390_regmap_3264` model normal vs “31-bit inferior with high GPRs” register exposure.
  - `s390_regsets[]` includes optional regsets for high GPRs, last-break, system-call, transaction diagnostic block, vector registers, and guarded storage.
  - `low_arch_setup` probes word size (`s390_get_wordsize`), HWCAP bits, and regset availability, then selects among many static tdatas (`linux32`, `linux64v1/v2`, `te`, `vx`, `gs`, etc.) and resizes regsets.
- Dependencies/integration:
  - Uses `linux-low.h`, `nat/gdb_ptrace.h`, `tracepoint.h`, `ax.h`, `linux-s390-tdesc.h`, ELF/regset headers.
  - Pairs with `linux-s390-ipa.cc` through shared tdesc enums.
- Integration role:
  - Standard debug path: ptrace register access plus careful conversion between 4-byte architectural views and 8-byte ptrace slots for PSW/GPR/orig-gpr.
  - Tracepoint path: emits large architecture-specific jump pads and bytecode helpers, including instruction relocation for PC-relative branches.
  - `get_ipa_tdesc_idx` exports the chosen runtime tdesc to the IPA.
- Risks/study notes:
  - Very stateful feature selection: global `have_hwcap_s390_high_gprs` / `have_hwcap_s390_vx` alter later behavior and regset choice.
  - Register marshalling for 31-bit-on-64-bit kernels is subtle, especially PSW mask/address splitting and paired GPR high/low handling.
  - Fast tracepoint relocation explicitly rejects some branch/call forms and rewrites others; this is a key study area for control-flow patching.
  - Separate emitters for s390 and s390x make this another major architecture backend comparable in complexity to PPC.
