# Research: sources/autoconf/build-aux/fetch.pl

## Purpose

`fetch.pl` refreshes Autoconf’s vendored maintenance files from upstream Savannah-hosted Git repositories such as gnulib, automake, config, and texinfo. It is the implementation behind the `fetch` maintainer target declared in `cfg.mk`.

## Important APIs/Data Structures

The central data structure is `%to_fetch`, a nested hash that maps destination subdirectories to upstream project names and then to lists of pathnames to retrieve. Helper routines include `catfile`, `splitpath`, `urlquote`, `savannah_url`, `slurp`, `replace_if_change`, and `fetch`. `replace_if_change` is particularly important because it performs atomic content replacement while preserving original permissions when possible.

## Control Flow

`main` parses an optional `-q/--quiet` flag and a required destination directory. It constructs an `HTTP::Tiny` client with SSL verification, refuses to proceed if Perl’s HTTPS support is unavailable, and then iterates `%to_fetch`. For each destination subdirectory, it decides whether fetched files need “editing” based on whether the path ends in `Autom4te`; such files have `Automake::` rewritten to `Autom4te::`. For each listed source file, `fetch` builds a cgit “plain file” URL on Savannah, downloads the content, trims trailing horizontal whitespace per line, optionally rewrites namespaces, and calls `replace_if_change` to atomically update the target only if the contents changed.

## Dependencies

The script requires Perl 5.14+, `HTTP::Tiny`, `Getopt::Long`, `File::Temp`, `File::Spec`, `File::stat`, `Fcntl`, and working SSL support such as `IO::Socket::SSL`. It depends on network access to `https://git.savannah.gnu.org/cgit/` and on the local destination directories already existing or being creatable by the caller.

## Integration Points

`cfg.mk` exposes this script through the `fetch` make target. The source file lists align with other imported helpers present in `build-aux`, top-level `GNUmakefile` and `maint.mk`, and Automake-derived Perl modules under `lib/Autom4te`. This makes `fetch.pl` the explicit update path for a large portion of the repository’s shared maintenance infrastructure.

## Risks

The update set is hard-coded, so missing files or stale pathnames upstream require code changes here. Network, TLS, or Savannah availability issues block updates outright. The script preserves permissions only when replacing an existing file; newly created outputs inherit temp-file defaults. The `Automake::` to `Autom4te::` rewrite is intentionally broad and could become unsafe if upstream content changes shape.

## Test/Build Signals

Observable signals include per-file “updated” or “unchanged” messages, fatal HTTPS capability diagnostics, and HTTP status failures for missing upstream files. A successful `make fetch` should refresh the imported helper set without producing unrelated diffs. Because updates are atomic and content-aware, repeated runs in a stable state should mostly report unchanged files.
