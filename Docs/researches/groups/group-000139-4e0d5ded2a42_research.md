## `sources/binutils-gdb/bfd/hosts/decstation.h`
- Purpose: host-parameter shim for DECstation/MIPS traditional core-file handling in BFD.
- Important symbols/configuration: maps OS VM constants to BFD host macros: `HOST_PAGE_SIZE=NBPG`, `HOST_MACHINE_ARCH=bfd_arch_mips`, text/data/stack start addresses from `USRTEXT/USRDATA/USRSTACK`; failing signal is extracted via `u.u_arg[0]`.
- Dependencies: `<sys/param.h>`, `<machine/vmparam.h>`, and an in-memory traditional core `u` area layout reachable through `core_bfd->tdata.trad_core_data`.
- Integration role: supplies per-host constants consumed by generic traditional core readers rather than implementing parsing itself.
- Risks: tightly coupled to legacy kernel header names and `struct user` field layout; signal extraction through `u_arg[0]` is non-obvious and ABI-fragile.
- Study notes: this file is almost entirely contract-by-macro; the key thing to verify elsewhere is which generic core backend consumes `HOST_*` and `TRAD_UNIX_CORE_FILE_FAILING_SIGNAL`.

## `sources/binutils-gdb/bfd/hosts/dpx2.h`
- Purpose: minimal DPX/2 host definitions for traditional core support.
- Important symbols/configuration: forces `NBPG` to `1`, defines `UPAGES` from `USIZE * NBPP`, and maps runtime addresses via `u.u_exdata.ux_datorg` and `USERSTACK`.
- Dependencies: `<sys/param.h>` plus a `u` structure with `u_exdata.ux_datorg`.
- Integration role: overrides page/core sizing semantics for a host where core section sizes are explicitly stated to be bytes, not pages.
- Risks: redefining `NBPG` to `1` is unusual and easy to misuse if shared with code expecting real page size; correctness depends on host headers supplying `USIZE`, `NBPP`, `USERSTACK`.
- Study notes: the interesting detail is the byte-oriented reinterpretation of page macros, which likely exists only to keep generic core code working.

## `sources/binutils-gdb/bfd/hosts/i386bsd.h`
- Purpose: host adaptation for i386 BSD traditional core files.
- Important symbols/configuration: derives `NBPG` from `PAGE_SIZE` if absent; sets `HOST_MACHINE_ARCH=bfd_arch_i386`, `HOST_TEXT_START_ADDR=USRTEXT`; `HOST_STACK_END_ADDR` differs for `__bsdi__` vs other BSDs; failing signal comes from `u.u_sig`; aliases `u_comm` to `u_kproc.kp_proc.p_comm`.
- Dependencies: `<machine/param.h>`, `<machine/vmparam.h>`, BSD `struct user` variants, and `bfd_vma`.
- Integration role: selects correct address-space interpretation across BSD variants without forking the generic core reader.
- Risks: compile-time OS branching hides ABI divergence; non-BSDI path explicitly documents uncertainty for BSD 4.4 compatibility.
- Study notes: the `u_comm` alias shows the backend expects a stable command-field name even when kernel structs differ.

## `sources/binutils-gdb/bfd/hosts/i386linux.h`
- Purpose: Linux/i386 traditional core-file tolerance knob.
- Important symbols/configuration: `TRAD_CORE_EXTRA_SIZE_ALLOWED 4096`.
- Dependencies: none beyond consumers of the macro.
- Integration role: tells generic traditional core parsing to accept up to 4 KiB of trailing data, documented here as a dumped `task_struct`.
- Risks: intentionally loose validation can accept malformed files; the comment admits the real structure size varies.
- Study notes: this is purely policy, not parsing logic.

## `sources/binutils-gdb/bfd/hosts/i386mach3.h`
- Purpose: Mach3/i386 host configuration for traditional core support.
- Important symbols/configuration: rewrites `UPAGES` from `16` to `2` to compensate for broken system headers; hard-fails at preprocessing time if `UPAGES` is neither `2` nor `16`; defines `HOST_PAGE_SIZE=1`, `HOST_SEGMENT_SIZE=NBPG`, `HOST_MACHINE_ARCH=bfd_arch_i386`, `USRTEXT/USRSTACK`.
- Dependencies: `<machine/vmparam.h>`, `<sys/param.h>`, and the semantics of `UPAGES` in `trad-core.c` per comment.
- Integration role: normalizes Mach header quirks so shared core logic interprets user-area size correctly.
- Risks: uses a bare `FIXME!!` token instead of `#error`, which is a build-system hazard compared with the cleaner `pc532mach.h` variant.
- Study notes: the `HOST_PAGE_SIZE=1` pattern, like `dpx2.h`, indicates generic core code sometimes wants byte counts masquerading as pages.

## `sources/binutils-gdb/bfd/hosts/m68klinux.h`
- Purpose: Linux/m68k traditional core compatibility definitions.
- Important symbols/configuration: allows `4096` extra trailer bytes and defines failing signal extraction from `trad_core_data->u.signal`.
- Dependencies: the traditional core `u` layout for m68k Linux.
- Integration role: another per-host specialization consumed by generic traditional core handling.
- Risks: assumes `u.signal` exists and stays stable; permissive trailer allowance may hide bad-format files.
- Study notes: notable contrast with `i386linux.h`: same trailer policy, different signal field.

## `sources/binutils-gdb/bfd/hosts/mipsmach3.h`
- Purpose: Mach3/MIPS host constants for traditional core parsing.
- Important symbols/configuration: `HOST_PAGE_SIZE=NBPG`, `HOST_MACHINE_ARCH=bfd_arch_mips`, runtime addresses from `USRTEXT/USRDATA/USRSTACK`.
- Dependencies: `<machine/vmparam.h>`, `<machine/machparam.h>`, `<sys/param.h>`.
- Integration role: thin OS/arch mapping layer for shared core logic.
- Risks: completely dependent on legacy Mach header availability and naming.
- Study notes: unlike `i386mach3.h`, no `UPAGES` fixup is needed here.

## `sources/binutils-gdb/bfd/hosts/news-mips.h`
- Purpose: NewsOS 3.2 Sony NEWS MIPS host definitions.
- Important symbols/configuration: standard `NBPG`, `bfd_arch_mips`, and `USRTEXT/USRDATA/USRSTACK` mappings.
- Dependencies: `<sys/param.h>`, `<machine/vmparam.h>`.
- Integration role: one more platform-specific macro bundle for generic traditional core parsing.
- Risks: highly version-specific comment; no compatibility shims if headers differ.
- Study notes: very small, so the only meaningful behavior lives in the consumers of these macros.

## `sources/binutils-gdb/bfd/hosts/pc532mach.h`
- Purpose: Mach host shim for PC532/ns532 traditional core support.
- Important symbols/configuration: fixes broken `UPAGES` units (`16` core-clicks => `2` pages), emits `#error` if unexpected, defines `HOST_PAGE_SIZE=1`, `HOST_SEGMENT_SIZE=NBPG`, `USRTEXT`, `USRSTACK`.
- Dependencies: `<machine/vmparam.h>`, `<sys/param.h>`.
- Integration role: same normalization role as `i386mach3.h`, but implemented more robustly.
- Risks: compile stops on unrecognized `UPAGES`, which is safer but can break portability to near variants.
- Study notes: compare with `i386mach3.h` for the same workaround implemented with a real preprocessor error.

## `sources/binutils-gdb/bfd/hosts/riscos.h`
- Purpose: host definitions for MIPS RISC/os core handling.
- Important symbols/configuration: remaps BSD43-prefixed constants (`BSD43_NBPG`, `BSD43_UPAGES`, `BSD43_USRTEXT`, etc.) onto generic names.
- Dependencies: `<bsd43/machine/machparam.h>`, `<bsd43/machine/vmparam.h>`.
- Integration role: bridges nonstandard header namespaces to the expectations of generic BFD core code.
- Risks: macro aliasing can leak into wider compilation units; assumes BSD43 compatibility headers are present.
- Study notes: this file is purely namespace translation.

## `sources/binutils-gdb/bfd/hosts/vaxbsd.h`
- Purpose: VAX BSD host configuration for traditional a.out/core behavior.
- Important symbols/configuration: `NO_CORE_COMMAND`, `HOST_PAGE_SIZE=1024`, `HOST_MACHINE_ARCH=bfd_arch_vax`, `HOST_TEXT_START_ADDR=0`, stack end computed as `0x80000000 - (UPAGES * NBPG)`, `HOST_BIG_ENDIAN_P` undefined.
- Dependencies: external definitions of `UPAGES`, `NBPG`, and the generic host-macro consumer.
- Integration role: captures VAX-specific paging and endianness assumptions for shared a.out/core code.
- Risks: page size intentionally differs from `NBPG` because of clustering; consumers must not conflate them.
- Study notes: this is one of the few host headers explicitly overriding endianness-related defaults.

## `sources/binutils-gdb/bfd/hosts/vaxlinux.h`
- Purpose: Linux/VAX traditional core settings.
- Important symbols/configuration: `TRAD_CORE_EXTRA_SIZE_ALLOWED=4096`, `HOST_MACHINE_ARCH=bfd_arch_vax`.
- Dependencies: macro consumers only.
- Integration role: Linux trailer-tolerance plus architecture tagging.
- Risks: no signal macro override here, so correctness depends on defaults elsewhere.
- Study notes: notably slimmer than BSD/VAX because it only adjusts what differs.

## `sources/binutils-gdb/bfd/hosts/x86-64linux.h`
- Purpose: Linux x86-64 proc/core ABI header used by BFD/GDB for ELF core notes, especially mixed 32/64-bit process models.
- Important symbols/configuration: defines aligned `a8_uint64_t`; advertises `HAVE_PRPSINFO32_T`, `HAVE_PRSTATUS32_T`, and `HAVE_PRPSINFO32_T_PR_PID`; declares explicit 32-bit and 64-bit register layouts (`user_regs32_struct`, `user_regs64_struct`), gregset typedefs, and `elf_prstatus32`, `elf_prstatusx32`, `elf_prstatus64`, `elf_prpsinfo32`, `elf_prpsinfo64`.
- Dependencies: glibc/Linux headers `<features.h>`, `<sys/time.h>`, `<sys/types.h>`, `<sys/procfs.h>`, `<stdint.h>`; uses `elf_siginfo`, `pid_t`, `ELF_PRARGSZ`.
- Integration role: gives BFD/GDB stable local type definitions for note parsing and proc-service emulation without depending on host libc exposing every historical variant.
- Risks: ABI-sensitive structure packing/alignment is critical; comments explicitly say this is for GDB-specific use and not general `/proc` parsing.
- Study notes: `prstatusx32` is the interesting hybrid: 32-bit timeval/process metadata with 64-bit register set, matching Linux x32 ABI needs.

## `sources/binutils-gdb/bfd/hppabsd-core.c`
- Purpose: standalone BFD backend for HPPA BSD-style core files whose layout differs enough from both traditional and HP-UX formats.
- Important symbols/configuration: `hppabsd_core_struct` stores signal, command, and `.data/.stack/.reg` sections; `make_bfd_asection` builds sections; `hppabsd_core_core_file_p` validates `struct user`, derives runtime page size from `u.u_pcb.pcb_pgsz`, checks file size consistency, then constructs sections and fills tdata; `core_hppabsd_vec` registers the target.
- Dependencies: BFD internals (`bfd_read`, `bfd_stat`, `bfd_make_section_with_flags`, `bfd_section_list_clear`), HPPA BSD headers such as `<machine/vmparam.h>`, `<machine/reg.h>`, `<sys/user.h>`.
- Integration role: plugs into the BFD target vector table as a read-only core-file format; exposes failing command/signal callbacks via the core jump table.
- Risks: many hard-coded structural assumptions (`u_dsize`, `u_ssize`, `KSTAKSIZE`, `USIZE`, section alignment `2`); file-size sanity check compares both `NBPG` and runtime `clicksz`, implying known PA 1.0 vs 1.1 mismatch hazards.
- Study notes: `swap_abort` and the `NO_GET/NO_PUT` hooks deliberately make this target non-swappable; it is a parser/view of existing native-format core files, not a general binary format backend.

## `sources/binutils-gdb/bfd/hpux-core.c`
- Purpose: BFD backend for HP-UX-style core files, including threaded dumps.
- Important symbols/configuration: `hpux_core_struct` stores signal, kernel/user thread ids, command; `make_bfd_asection` creates sections at current file position; `thread_section_p` identifies `.reg/<tid>` sections; `hpux_core_core_file_p` iterates `corehead` records and handles `CORE_EXEC`, `CORE_PROC`, data/stack/text/memory-map records, aliasing the active thread’s registers to `.reg`; `core_hpux_vec` registers the target.
- Dependencies: BFD core APIs plus HP-UX headers like `<sys/core.h>`, `<sys/utsname.h>`, optional `<machine/reg.h>`; conditional logic for `CORE_ANON_SHMEM` and thread id presence.
- Integration role: decodes segmented HP-UX core streams into BFD sections that GDB can consume, including multi-thread register section naming conventions.
- Risks: parser is record-type driven and rejects unknown non-`CORE_NONE` types; section naming conflates all data-like records into `.data`, so multiple segments rely on `bfd_make_section_anyway_with_flags`; threading behavior depends on subtle `proc_info.sig != -1` semantics.
- Study notes: the `.reg` plus `.reg/<tid>` aliasing is the key GDB integration contract; comments explicitly say `.reg2` is reserved for FP regs, hence the slash naming.

## `sources/binutils-gdb/bfd/i386aout.c`
- Purpose: a.out backend specialization for i386, targeted here at DJGPP/GO32-style binaries.
- Important symbols/configuration: a.out layout macros (`N_TXTOFF=0x20`, `N_TXTADDR` conditional on `ZMAGIC`, `TARGET_PAGE_SIZE=4096`, `SEGMENT_SIZE=0x400000`, `DEFAULT_ARCH=bfd_arch_i386`); `i386aout_write_object_contents` forces `M_386` machine type and standard reloc entry size before `WRITE_HEADERS`; backend data says text includes header and exec header is not counted.
- Dependencies: generic a.out framework via `aout/aout64.h`, `libaout.h`, `aout-target.h`, and BFD object/header helpers.
- Integration role: mostly macro/config specialization layered atop shared a.out implementation.
- Risks: comments admit these numbers are only known-good for GO32; other 386 a.out variants may need split backends.
- Study notes: the file is small because `aout-target.h` and `libaout.h` provide almost all behavior through macro-driven reuse.

## `sources/binutils-gdb/bfd/i386bsd.c`
- Purpose: BSD-flavored i386 a.out target definition.
- Important symbols/configuration: `BYTES_IN_WORD=4`, `N_HEADER_IN_TEXT=0`, `TEXT_START_ADDR=0`, `TARGET_PAGE_SIZE=SEGMENT_SIZE=4096`, `DEFAULT_ARCH=bfd_arch_i386`, `MACHTYPE_OK` accepts `M_386` or `M_UNKNOWN`.
- Dependencies: `libaout.h` and `aout-target.h`; standard BFD headers.
- Integration role: selects BSD-specific a.out layout/acceptance policy while reusing generic implementation.
- Risks: machine-type acceptance is permissive (`M_UNKNOWN`), which may broaden recognition beyond strictly tagged BSD/i386 files.
- Study notes: compared with `i386aout.c`, this file contains only declarative knobs and no custom write path.

## `sources/binutils-gdb/bfd/i386lynx.c`
- Purpose: LynxOS i386 a.out backend with custom relocation I/O and optional core hooks.
- Important symbols/configuration: overrides `WRITE_HEADERS` to emit symbols before relocation in Lynx-specific order; defines `swap_std_reloc_out/in`, `swap_ext_reloc_out/in`, `slurp_reloc_table`, `squirt_out_relocs`, and `canonicalize_reloc`; `MOVE_ADDRESS` converts a.out absolute relocation encoding to BFD section-relative form.
- Dependencies: shared a.out machinery (`libaout.h`, `aout/aout64.h`, `aout-target.h`), Lynx relocation bit macros/types, optional `LYNX_CORE` core callbacks.
- Integration role: adapts Lynx’s relocation encoding/decoding to BFD’s internal `arelent` model while preserving the generic a.out target scaffolding.
- Risks: relocation parsing uses hand-decoded bitfields and big-endian constants in the input path; `r_index = bytes->r_index[1]` looks intentionally narrow and is easy to misunderstand without format context. `MOVE_ADDRESS` macro is dense and correctness-critical.
- Study notes: this file is the main example in this set of BFD’s “shared generic core plus local relocation dialect” design.

## `sources/binutils-gdb/bfd/i386msdos.c`
- Purpose: BFD backend for plain MS-DOS MZ executables, treated as a simple executable format rather than PE/NE/LE.
- Important symbols/configuration: `msdos_object_p` validates `IMAGE_DOS_SIGNATURE`, rejects PE/NE/LE/LX by probing `e_lfanew`, creates a single `.text` section starting at header paragraph boundary; `msdos_write_object_contents` emits a 512-byte DOS header and computes page counts/stack pointer; `msdos_set_section_contents` maps section VMA directly after the fixed header.
- Dependencies: `coff/msdos.h`, a.out helper `aout_32_mkobject`, generic BFD jump-table helpers.
- Integration role: provides minimal executable read/write support for old DOS binaries and reuses generic/no-symbol/no-reloc behaviors for most of the vector.
- Risks: assumes a single loadable `.text`-style payload and does not model relocations or symbols; several header constants are marked `XXX???`, so emitted metadata is pragmatic rather than fully explained.
- Study notes: the backend chooses `bfd_mach_i386_i8086`, reflecting 16-bit execution even though it lives under i386 naming.

## `sources/binutils-gdb/bfd/ihex.c`
- Purpose: BFD backend for Intel HEX text files, supporting read, sectionization, and writeback.
- Important symbols/configuration: `ihex_scan` parses records line-by-line, validates hex digits/checksums, tracks `segbase` and `extbase`, creates one section per contiguous data span, and handles record types `0..5`; `ihex_set_section_contents` stores output fragments sorted by LMA; `ihex_write_object_contents` emits data records in `CHUNK`-sized pieces plus extended address/start records and EOF.
- Dependencies: `libiberty` hex helpers via `hex_init/hex_value/hex_p`, `safe-ctype.h`, BFD allocation/section APIs.
- Integration role: maps a textual ROM image format into BFD’s section abstraction and back, with architecture largely ignored.
- Risks: record-type handling is strict; malformed checksums or unsupported types hard-fail. Write path only supports 32-bit address space and contains subtle Intel-segment vs linear-address switching logic.
- Study notes: contiguous input records are coalesced into sections by VMA adjacency, but actual bytes are lazily loaded later by `ihex_read_section`.

## `sources/binutils-gdb/bfd/init.c`
- Purpose: documentation/anchor file for BFD initialization.
- Important symbols/configuration: only includes `sysdep.h`, `bfd.h`, `libbfd.h` and contains Texinfo-style `SECTION`/`SUBSECTION` comments.
- Dependencies: header-level only.
- Integration role: likely part of generated documentation or a compilation unit reserved for initialization routines defined elsewhere in the full source tree.
- Risks: no executable logic here; usefulness depends on surrounding build/doc extraction conventions.
- Study notes: in this prompt slice, this file is documentation scaffolding, not behavior.

## `sources/binutils-gdb/bfd/irix-core.c`
- Purpose: BFD backend for IRIX core files, including 32-bit and 64-bit variants.
- Important symbols/configuration: `sgi_core_struct` stores signal and command; `do_sections`/`do_sections64` walk `vmap` entries and materialize `.data`, `.stack`, optional `.mapfile`; `irix_core_core_file_p` validates `coreout` magic/version, loads section maps, requires GP/FP/special register descriptors to be contiguous, then creates a combined `.reg` section and sets `bfd_arch_mips`.
- Dependencies: `<core.out.h>`, BFD section/seek/read APIs, IRIX `coreout`, `vmap`, and `idesc` structures.
- Integration role: native core parser that converts IRIX’s descriptor-rich core format into BFD sections and standard core callbacks.
- Risks: rejects noncontiguous register storage entirely; only selected `v_type` mappings become sections, so unsupported mappings are silently skipped.
- Study notes: the combined `.reg` section is assembled purely by file contiguity check, not by semantic restructuring.

## `sources/binutils-gdb/bfd/libaout.h`
- Purpose: central internal header for BFD’s shared a.out implementation across many variants.
- Important symbols/configuration: architecture-width parameterization (`GET_WORD`, `PUT_WORD`, `NAME`, `JNAME`, `BYTES_IN_WORD`); linker hash types (`aout_link_hash_entry`, `aout_link_hash_table`); `aout_backend_data` callback/config table; `internal_exec` in-memory executable header; machine-type enum; `aoutdata` tdata structure and accessor macros; large prototype surface for generic a.out operations; default `WRITE_HEADERS` macro and `aout_section_merge_with_text_p`.
- Dependencies: `bfdlink.h`, many BFD core types/macros, external a.out format structs declared forward.
- Integration role: this is the shared contract that lets tiny target files such as `i386bsd.c` define formats via macros and callbacks instead of rewriting logic.
- Risks: extremely macro-heavy and configuration-sensitive; compile-time `ARCH_SIZE` changes many type and symbol names. Small macro differences can alter object layout or emitted file semantics.
- Study notes: if studying a.out support, this is the hub; target-specific `.c` files mostly feed knobs into this header’s shared machinery.

## `sources/binutils-gdb/bfd/libbfd-in.h`
- Purpose: implementation-only internal BFD declarations and helper macros used across the library.
- Important symbols/configuration: `set_tdata`, `bfd_in_memory`, archive metadata structs (`artdata`, `areltdata`), huge catalog of generic helper prototypes for archive/core/symbol/reloc/link backends, `BFD_ASSERT`/`abort` redirection to `_bfd_abort`, helper macros for backend jump tables, mmap helpers, `_bfd_alloc_and_read`, `_bfd_mmap_*`, `_bfd_mmap_read_temporary`, and declarations for generic DWARF/stabs/link functionality.
- Dependencies: `hashtab.h`, `hidden.h`, many BFD core headers/types; optional `mmap`.
- Integration role: effectively the private ABI of libbfd; target backends and core library code include this to share fallback implementations and hidden utility routines.
- Risks: very broad surface area and many inline helpers; changes here ripple across almost every backend. The custom `abort` macro means internal assertion failures deliberately route through BFD diagnostics.
- Study notes: the jump-table helper macros and no-op/error stubs explain why many target vectors in this prompt are concise.

## `sources/binutils-gdb/bfd/libbfd.c`
- Purpose: internal libbfd utility implementation: generic stubs, memory allocation, endian accessors, mmap-backed section I/O, and a few generic predicates/helpers.
- Important symbols/configuration: implements `_bfd_bool_*` no-op/error helpers used in target vectors; `_bfd_norelocs_*` and `_bfd_nocore_*` defaults; `bfd_malloc/realloc/realloc_or_free/zmalloc/alloc/zalloc/release`; endian primitives `bfd_get{b,l}{16,24,32,64}`, `bfd_put{b,l}{16,24,32,64}`, `bfd_get_bits`, `bfd_put_bits`; `_bfd_generic_get_section_contents` and `_bfd_generic_set_section_contents`; `bfd_log2`; `bfd_generic_is_local_label_name`; safe LEB128 read/write; optional mmap page-size initialization and persistent/temporary mmap helpers.
- Dependencies: `elf-bfd.h`, `objalloc.h`, optional `mmap`, standard libc allocation and memory ops.
- Integration role: this is the shared runtime substrate that many backends in this prompt depend on implicitly through target vectors and helper macros.
- Risks: generic read helpers must be correct for all backends; mmap paths have archive/section edge cases and dual ownership modes (`malloc` vs `mmap`) encoded through size/base conventions.
- Study notes: two important themes are visible here: BFD centralizes error-policy stubs for target vectors, and it avoids host-endianness assumptions by doing all byte-swapping manually.
