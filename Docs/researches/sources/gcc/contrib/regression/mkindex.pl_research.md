# Research: sources/gcc/contrib/regression/mkindex.pl

## Purpose
Copies `.log` and `.sum` files out of a GCC build tree, compresses them, and generates an `index.html` so the logs can be browsed over HTTP.

## Important APIs/Data Structures
Uses `File::Find` to discover files, `File::Path` to recreate destination subdirectories, and an `@files` list of `[compressed_name, display_name, size]` rows that later feed the HTML table.

## Control Flow
The script validates arguments and insists on an absolute destination path, removes the existing destination tree, walks the source tree to copy/compress each `.log` or `.sum` file to a parallel path under the destination, sorts the collected file list, and emits a strict XHTML index page linking to all compressed artifacts.

## Dependencies
Requires Perl, `gzip`, and filesystem permissions for recursive delete/create operations.

## Integration Points
Fits after an automated regression build to publish logs for remote inspection without exposing the whole build tree or bulky binaries.

## Risks
It unconditionally erases the destination tree before repopulating it. Only `.log` and `.sum` files are included, so some debugging context may still be missing.

## Test/Build Signals
Successful output is a populated destination tree containing `.gzip` files and a browsable `index.html`.
