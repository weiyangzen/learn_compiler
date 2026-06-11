# Research: sources/binutils-gdb/gdbserver/linux-s390-tdesc.h

Source group: `group-000408-15fd13277b37`
Grouped report: `Docs/researches/groups/group-000408-15fd13277b37_research.md`

## `sources/binutils-gdb/gdbserver/linux-s390-tdesc.h`
- Purpose: Shared S/390 target-description ABI header for server and IPA code.
- Important symbols/config:
  - `enum s390_linux_tdesc` is the compact identifier set for 31-bit, 64-bit, TE, VX, and GS tdesc variants.
  - Declares `init_registers_*` and `tdesc_*` symbols for auto-generated S/390 and S/390X target descriptions, with build-mode guards.
- Dependencies/integration:
  - Included by both `linux-s390-low.cc` and `linux-s390-ipa.cc`.
  - Works like the PPC shared tdesc header: enum values are ABI-significant.
- Integration role:
  - Central contract for mapping active runtime tdescs to an integer index consumable by the in-process agent.
  - Also centralizes declarations of generated register-description initializers.
- Risks/study notes:
  - Conditional compilation differs between `__s390x__` and non-IPA/non-s390x builds, so visibility of declarations depends on how the component is built.
  - Enum stability is important because indices are exchanged across components.
