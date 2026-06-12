# Research: sources/automake/m4/lispdir.m4

## Purpose
`lispdir.m4` determines where Emacs Lisp byte-compiled files should be installed and exposes that path as `lispdir`.

## Important APIs/Data Structures
- Public macro: `AM_PATH_LISPDIR`.
- Variables: `EMACS`, `EMACSLOADPATH`, and substituted `lispdir`.
- Cache variable: `am_cv_lispdir`.

## Control Flow
- The macro normalizes the special `EMACS=t` case seen when running under Emacs, then discovers `emacs` or `xemacs`.
- It honors `--with-lispdir` if provided.
- Otherwise it runs Emacs in batch mode, dumps `load-path`, and uses `sed` to map a suitable `site-lisp` path into `${libdir}` or `${datarootdir}` form.
- If discovery fails, it falls back to `${datadir}/emacs/site-lisp`.

## Dependencies
- Depends on a runnable Emacs/XEmacs for best results, `sed`, and `AC_RUN_LOG`.
- Uses core Autoconf variable and cache macros.
- Consumed only by projects that install Emacs Lisp assets.

## Integration Points
- Downstream Automake makefiles can use `$(lispdir)` for installation targets.
- The macro's output aligns with Automake's philosophy of installing package-managed language assets into site-specific extension directories.
- Packaged with the standard M4 set via `m4/local.mk`.

## Risks
- Running arbitrary Emacs variants in batch mode is fragile; comments explicitly note some emacsen can misbehave.
- Load-path parsing depends on recognizable site-lisp directory patterns.
- The fallback is conservative but may not match distro conventions if the detection path fails.

## Test/Build Signals
- Configure output should report the discovered or overridden lisp directory.
- Successful installation of `.el`/`.elc` files into the expected path is the downstream signal.
- Cache reuse through `am_cv_lispdir` means repeated configure runs should remain stable on the same host.
