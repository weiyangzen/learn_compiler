# Research: sources/binutils-gdb/gprof/Makefile.am

Source group: `group-000451-57e7f1214911`
Grouped report: `Docs/researches/groups/group-000451-57e7f1214911_research.md`

## `sources/binutils-gdb/gprof/Makefile.am`

Purpose: Automake source for building `gprof`, generating docs/manpages, and wiring localization/tests.

- Important configuration:
  - `SUBDIRS = po testsuite` includes translations and tests.
  - `bin_PROGRAMS = gprof`; executable is built from shared profiling sources plus generated blurbs `flat_bl.c`, `bsd_callg_bl.c`, `fsf_callg_bl.c`.
  - `AM_CPPFLAGS` enables `DEBUG`, includes BFD/include paths, intl/largefile flags, and `LOCALEDIR`.
  - Links against `../bfd/libbfd.la` and `../libiberty/libiberty.a`.

- Generated/build-time assets:
  - `.m.c` rule runs `gen-c-prog.awk` to turn `.m` sources into generated C blurbs, deriving `FUNCTION=..._blurb`.
  - `config.texi` is generated from `top_srcdir`.
  - `gprof.1` is generated from `gprof.texi` via `texi2pod.pl` and `pod2man`.
  - `po/POTFILES.in` is rebuilt from `POTFILES` only in maintainer mode.

- Integration role:
  - Defines the canonical source list for `gprof` front-end and per-architecture call-graph helpers, including `aarch64.c`.
  - Couples docs build to Texinfo/BFD doc include paths.
  - Uses `development.sh` indirectly for warning policy (`-Werror` default logic).

- Risks:
  - Generated source/doc flow depends on awk, perl, pod2man, texinfo tooling, and maintainer-mode behavior.
  - `config.texi` appends with `>>`, so stale files could accumulate if not cleaned correctly.
  - The Apple `gmake` hack (`%.o:%.m`) suggests historical portability fragility.

- Study notes:
  - This is the authoritative handwritten build spec; compare against `Makefile.in` only to see configure/automake expansion, not intent.
