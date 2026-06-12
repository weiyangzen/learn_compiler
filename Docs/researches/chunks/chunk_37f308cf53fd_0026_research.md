# Chunk Research: chunk_37f308cf53fd_0026

Source path: `sources/newlib-cygwin/newlib/Makefile.in`  
Line range: 51038-51594

## Scope

This chunk is the generated Automake tail of `newlib/Makefile.in`. It defines high-level clean/install/documentation/test/multilib targets, archive assembly for `libc.a`, `libg.a`, and `libm.a`, target include staging, DejaGnu test setup, and documentation generation rules for libc and libm. It is make/shell build logic, not C source: the public surface is make targets, variables consumed from configure/Automake, pattern rules, and shell command recipes.

The chunk starts immediately after a `Makefile` removal command belonging to the preceding clean rule, then runs through `.NOEXPORT`, which suppresses automatic variable export for older GNU make versions.

## APIs And Build Targets

Visible user-facing or recursive make targets include:

- Documentation aliases and install targets: `dvi`, `dvi-am`, `html`, `html-am`, `info`, `info-am`, `pdf`, `pdf-am`, `ps`, `ps-am`, `install-dvi`, `install-html`, `install-info`, `install-pdf`, `install-ps`, `install-man`, `man`.
- Install and uninstall aggregators: `install-data-am`, `install-exec-am`, `install-data-local`, `install-exec-local`, `uninstall-am`.
- Clean targets: `distclean-am`, `maintainer-clean`, `maintainer-clean-am`, `mostlyclean`, `mostlyclean-am`, `clean-local`, `mostlyclean-local`, `distclean-local`, `maintainer-clean-local`.
- Archive/object targets: `stamp-libc-math-objects`, `libc.a`, `libg.a`, `libm.a`, `crt0.o`, `crt1.o`, conditional multilib copies under `$(BUILD_MULTISUBDIR)`.
- Include staging targets: `targ-include`, `targ-include/newlib.h`, `targ-include/_newlib_version.h`, `targ-include/sys`, `targ-include/machine`, `targ-include/bits`, and `stmp-targ-include`.
- Multilib recursive targets: `all-multi`, `install-multi`, `mostlyclean-multi`, `clean-multi`, `distclean-multi`, `maintainer-clean-multi`, `check-multi`, plus local hooks such as `all-local: all-multi`.
- Test targets: `site.exp` and `check-DEJAGNU`.
- Documentation build rules gated by `@HAVE_DOC_TRUE@`: `$(MKDOC)`, `doc/makedoc.o`, `.c.def`, `.c.xml`, libc/libm DVI/XML/man stamp targets.
- Maintenance target: `unidata`, which regenerates Unicode data tables by running `mkunidata -u` in libc string and ctype source directories.

The chunk also updates special make metadata via `.MAKE`, `.PHONY`, `.PRECIOUS: Makefile`, `.MAKE .PHONY`, `.PHONY: $(PHONY)`, and `.NOEXPORT`.

## Control Flow

The control flow is driven by make dependencies and shell recipes:

1. Documentation install targets collect generated output lists such as `$(DVIS)`, `$(HTMLS)`, `$(INFO_DEPS)`, `$(PDFS)`, and `$(PSS)`, create destination directories under `$(DESTDIR)`, normalize source-vs-build directory paths, and install files with `$(INSTALL_DATA)`.
2. `install-info-am` additionally runs `install-info` when `$(am__can_run_installinfo)` allows it, but treats registration failure as non-fatal with `|| :`.
3. Clean/maintainer targets aggregate Automake-generated clean phases and delete generated dependency directories, `Makefile`, configure distribution files, and `autom4te.cache`.
4. Static archive rules remove stale archives, uniquify object lists through `$(AWK_UNIQUE_OBJS)`, invoke `$(AR) $(ARFLAGS)`, and run `$(RANLIB)`. `libg.a` is materialized as a hard link to `libc.a` when possible, falling back to copy.
5. Conditional multilib rules, enabled by `@HAVE_MULTISUBDIR_TRUE@`, create `$(BUILD_MULTISUBDIR)` and link/copy startup objects and libraries into that subdirectory.
6. `stmp-targ-include` rebuilds the `targ-include` staging tree from scratch after `config.status`, then copies configured machine/sys/shared-machine headers into target include subdirectories before touching the stamp file.
7. `install-data-local` installs libraries, re-creates installed `libg.a`, and, only when `$(MULTISUBDIR)` is empty, populates the target include tree with generic, machine, shared-machine, sys, bits, rpc, and ssp headers, then removes headers listed in `$(NO_INCLUDE_LIST)`.
8. Multilib targets delegate work to `$(MULTIDO)` or `$(MULTICLEAN)` with `DO=<action>` and include `# $(MAKE)` comments so GNU make's job server remains active.
9. `site.exp` writes generated DejaGnu configuration into a temporary file, preserves any user-overridden trailing section from an existing `site.exp`, rotates the previous file to `site.bak`, and then moves the temp file into place.
10. `check-DEJAGNU` prepares `testsuite/site.exp`, resolves local in-tree `expect`, Tcl, and DejaGnu `runtest` tools when available, then runs the newlib testsuite if `runtest --version` succeeds.
11. Documentation rules compile `doc/makedoc` with `CC_FOR_BUILD`, chew C sources into `.def` or `.xml`, concatenate chapter files into target dependency TeX files using `move-if-change`, transform DocBook XML with `xsltproc`, and generate/install man pages with `xmlto`.

## State And Generated Artifacts

Persistent build-state artifacts visible in this chunk include:

- Installed documentation and headers under `$(DESTDIR)$(dvidir)`, `$(DESTDIR)$(htmldir)`, `$(DESTDIR)$(infodir)`, `$(DESTDIR)$(pdfdir)`, `$(DESTDIR)$(psdir)`, `$(DESTDIR)$(toollibdir)`, `$(DESTDIR)$(tooldir)/include`, and `$(DESTDIR)$(mandir)/man3`.
- Local build products: `libc.a`, `libg.a`, `libm.a`, `crt0.o`, `crt1.o`, `stamp-libc-math-objects`, `targ-include/`, `stmp-targ-include`, generated `newlib.h`, `_newlib_version.h`, `site.exp`, `site.bak`, `testsuite/site.exp`, `doc/makedoc`, `doc/makedoc.o`, `libc/*.xml`, `libm/*.xml`, `libc/*.3`, `libm/*.3`, and stamp files.
- Derived include staging state controlled by `machine_dir`, `shared_machine_dir`, `sys_dir`, `CRT0_DIR`, `CRT1_DIR`, `CRT0`, and `CRT1`.
- Conditional state from configure substitutions such as `@HAVE_MULTISUBDIR_TRUE@`, `@HAVE_DOC_TRUE@`, and `@MAINTAINER_MODE_TRUE@`.

The Makefile does not own application runtime state. Its mutable state is the filesystem layout created, copied, linked, removed, or stamped by recipes.

## Dependencies

This chunk depends on standard Automake/configure variables and helper macros defined earlier in the file, including `NORMAL_INSTALL`, `POST_INSTALL`, `am__base_list`, `am__strip_dir`, `am__can_run_installinfo`, `am__CONFIG_DISTCLEAN_FILES`, `DEPDIR`, `DESTDIR`, install directories, documentation file lists, archive object lists, and verbosity variables such as `AM_V_GEN`, `AM_V_at`, and `AM_V_AR`.

Tool dependencies visible in recipes include `sed`, `rm`, `mkdir`/`$(MKDIR_P)`/`$(mkinstalldirs)`, `cp`, `ln`, `basename`, `dirname`, `pwd`, `AR`, `RANLIB`, `install-info`, `expect`, `runtest`, Tcl library discovery, `CC_FOR_BUILD`, `CHEW`, `DOCBOOK_CHEW`, `TEXI2DOCBOOK`, `xsltproc`, `xmlto`, and `$(SHELL)`.

Source-tree dependencies include generic libc headers under `libc/include`, machine-specific headers under `libc/machine/$(machine_dir)` and optional `libc/machine/$(shared_machine_dir)`, system headers under `libc/sys/$(sys_dir)`, documentation sources under libc/libm chapter lists, `doc/makedoc.c`, `refcontainers.xslt`, `man.xsl`, iconv dependency generator inputs, and the testsuite directory. The `move-if-change` helper is referenced through `$(newlib_basedir)/../move-if-change`.

## Risks

- This is generated `Makefile.in` content. Manual edits can be overwritten by Automake regeneration and may need corresponding changes in `Makefile.am` or generator inputs.
- Several recipes rely on unquoted shell expansions in loops, especially header installation and generated file paths. The tree likely assumes source and build paths without whitespace or shell metacharacters.
- `stmp-targ-include` removes and recreates `targ-include` and its own stamp before copying headers. A failed copy can leave include staging partially rebuilt and force subsequent targets to retry.
- `install-data-local` conditionally skips broad header installation when `$(MULTISUBDIR)` is non-empty. Incorrect multilib variable propagation could install headers from the wrong build lane or omit them.
- Hard-link fallback patterns for `libg.a` and multilib library/startup-object copies can produce either linked or independent files depending on filesystem support, which can affect later mutation assumptions.
- `install-info-am` ignores `install-info` failures, so documentation files may be copied even if the Info directory index is not updated.
- `check-DEJAGNU` tolerates a missing runnable `runtest` by warning rather than failing, so a `make check` path may appear successful despite tests not running.
- Header installation removes entries in `$(NO_INCLUDE_LIST)` after bulk copy. If that list is incomplete or stale, disallowed headers remain installed; if overbroad, valid installed headers are removed.
- Documentation generation depends on optional tools and configure gates. Missing `xsltproc`, `xmlto`, `CHEW`, or `DOCBOOK_CHEW` will only affect doc-enabled builds, but failures happen late in the doc target graph.

## Unresolved Cross-Chunk References

- The chunk begins at the tail of a preceding rule; line 51038 is only a `Makefile` removal command, so the complete target header and context for that command are in the previous chunk.
- Most variables used here are defined earlier in `Makefile.in` or substituted by `configure`; this chunk alone cannot validate their default values, quoting conventions, or complete dependency lists.
- The actual Automake source for these generated rules likely lives in `newlib/Makefile.am` and included Automake templates. Regeneration behavior cannot be fully determined from this chunk alone.
- Object lists for `libc.a` and `libm.a`, math objects imported into libc, documentation chapter lists, chew output lists, and iconv mkdeps outputs are all declared outside this line range.
- The target-specific header source trees referenced by `machine_dir`, `shared_machine_dir`, and `sys_dir` are outside this chunk. Whether their glob patterns always match real files depends on configure-selected target values.
- `check-am`, top-level `check`, `install-am`, and other aggregate targets that call these local targets are declared earlier; this chunk shows the local endpoints but not the full caller graph.
