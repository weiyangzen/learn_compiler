# Research: sources/autoconf/build-aux/help-extract.pl

## Purpose

`help-extract.pl` extracts `--help` and `--version` text directly from Autoconf’s Perl script templates without executing the generated programs. It exists to support manpage generation from source forms even when built wrappers or installed binaries do not yet exist.

## Important APIs/Data Structures

The main helpers are `eval_qq_no_interpolation`, `extract_channeldefs_usage`, `extract_perl_assignment`, `extract_assignment`, and `main`. Environment variables such as `top_srcdir`, `channeldefs_pm`, `PACKAGE_NAME`, `VERSION`, and `RELEASE_YEAR` are treated as required inputs. The extracted values are the assignments to Perl variables named `help` or `version` inside the source template.

## Control Flow

`main` validates the command line and required environment variables, normalizes `--help`/`--version` into `help` or `version`, derives the command name from the `.in` source path, and resolves both the script source and `ChannelDefs.pm` path relative to `top_srcdir`. `extract_assignment` opens the source, inspects the first line to verify that it is a Perl-like source template, and then delegates to `extract_perl_assignment`. That parser searches for the target variable assignment, stitches together multiline double-quoted strings, optionally inlines usage text from `Autom4te::ChannelDefs::usage`, and evaluates escapes without performing variable interpolation. Finally, the script substitutes `$0`, `@PACKAGE_NAME@`, `@VERSION@`, and `@RELEASE_YEAR@` placeholders before printing the extracted text.

## Dependencies

The script depends on Perl 5.10+, `File::Spec::Functions`, and the structural conventions of Autoconf’s Perl `.in` templates. It is designed to be launched by `help2man` wrappers rather than by users directly.

## Integration Points

The file comment explicitly says it is run through wrappers in `man/`, such as `man/autoconf.w`, and receives its configuration from the build environment. This lets the manpage build avoid depending on generated scripts from `bin/local.mk`, which preserves the ability to build release tarballs without `help2man` installed.

## Risks

The extractor is structural, not a full Perl parser. It assumes help/version text is expressed as direct double-quoted assignments and that `Autom4te::ChannelDefs::usage` appears in a very specific concatenation form. If template coding style changes substantially, extraction will fail with “unexpected EOF” or “language not recognized”. Because it uses `eval` after escaping `$` and `@`, malformed string syntax can also become fatal.

## Test/Build Signals

The manpage-generation workflow is the main signal: successful help2man runs imply this extractor correctly found and rendered the source text. Failures are explicit when required environment variables are absent, the source is not recognized as Perl, or the expected assignment structure is missing. Placeholder substitution in the output also confirms that build-time metadata reached the script correctly.
