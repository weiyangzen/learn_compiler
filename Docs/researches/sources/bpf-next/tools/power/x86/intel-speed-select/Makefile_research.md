# Research: sources/bpf-next/tools/power/x86/intel-speed-select/Makefile

Source group: `group-004566-ad41d61ccd3c`
Grouped report: `Docs/researches/groups/group-004566-ad41d61ccd3c_research.md`

## `sources/bpf-next/tools/power/x86/intel-speed-select/Makefile`
- Purpose: build/install rules for the `intel-speed-select` userspace tool in the kernel `tools/` tree.
- Build setup:
  - Includes `../../../scripts/Makefile.include`, disables built-in make rules with `MAKEFLAGS += -r`.
  - Computes `srctree` manually when building out of tree.
  - Adds `-O2 -Wall -g -D_GNU_SOURCE`, `-I$(OUTPUT)include`, and libnl include flags; links against `-lnl-genl-3 -lnl-3`.
- Dependency handling:
  - `NL3_CFLAGS` comes from `pkg-config --cflags libnl-3.0`, falling back to `-I/usr/include/libnl3`.
  - `prepare` symlinks kernel UAPI headers into `$(OUTPUT)include/linux/isst_if.h` and `thermal.h`, allowing the userspace build to consume current kernel ABI headers outside the source tree.
- Build flow:
  - `ALL_TARGETS := intel-speed-select`
  - intermediate object bundle: `$(OUTPUT)intel-speed-select-in.o`
  - recursive sub-build: `$(MAKE) $(build)=intel-speed-select`
  - final link: `$(CC) $(CFLAGS) $< $(LDFLAGS) -o $@`
- Cleanup/install:
  - `clean` removes built binaries, the symlinked header, and object/dependency files.
  - `install` copies built programs to `$(DESTDIR)$(bindir)`.
- Integration role: bridges kernel-tree build infrastructure and a userspace binary that depends on kernel UAPI ABI definitions plus libnl.
- Risks and study notes:
  - The build assumes libnl generic netlink libraries are installed and linkable.
  - Header symlinks tie the userspace tool ABI to the checked-out kernel tree; that is intentional, but it means build results depend on kernel source version.
  - Only `isst_if.h` is explicitly removed in `clean`; `thermal.h` is left behind unless the whole include dir is deleted elsewhere.
