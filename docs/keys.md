# TieSheet keys

TiePaper's keys are used wherever they mean something in a sheet. **Control commands:** hold Ctrl and
press the key, *or* tap and release Ctrl and then press the key (the status line shows `CTRL`). Capital
letters mean Ctrl+Shift. Press **F1** in the program for this list.

## Moving and selecting

| Keys | Action |
|------|--------|
| arrows | Move one cell |
| Ctrl+arrows | Jump to the edge of a block of cells |
| Home / End | First column / last used column |
| Ctrl+Home / Ctrl+End | Top left / the last used cell |
| PgUp / PgDn | A screen up / down |
| Ctrl+G | Go to a cell, e.g. `B12` |
| Ctrl+F / Ctrl+H | Find / hunt for the next one |
| Shift+arrows | Select cells |
| Ctrl+Space | Select the column |
| Alt+A | Select everything |
| Esc | Clear the selection |
| mouse | click, drag, double-click to edit, wheel scrolls, Ctrl+wheel zooms |

## Entering

| Keys | Action |
|------|--------|
| type | Replace what is in the cell |
| F2 | Edit what is in the cell |
| Enter / Tab | Finish and move down / right (with Shift: up / left); outside an entry they just move |
| Up / Down | Finish and move |
| Esc | Cancel the entry |
| arrows in a formula | Right after you type `=`, `(`, `,`, `;`, an operator or `:` the arrows pick a cell and write its name; Shift+arrows pick a block; after typing `A1:` the arrows pick the far corner. Any other key goes back to editing the text; with F2 the arrows just move through the text until you type something |
| Delete, Ctrl+E | Clear the selected cells |

## Copying, filling, undo

| Keys | Action |
|------|--------|
| Alt+C, Alt+X, Alt+V | Copy / cut / paste with the system clipboard (formulas copied inside TieSheet keep working, their references move) |
| Ctrl+Insert, Shift+Delete, Shift+Insert | The same three |
| Ctrl+D / Ctrl+R | Fill down / right from the first row / column of the selection (one cell: from the cell above / left) |
| Ctrl+Z / Ctrl+Shift+Z | Undo / redo |

## Layout, files

| Keys | Action |
|------|--------|
| Ctrl++ / Ctrl+- | Insert / delete the selected rows (after Ctrl+Space: the selected columns); formulas follow, and what pointed at a deleted row or column shows `#REF!` |
| F5 | Sort a block of rows by one column (asks which column, which way, and whether the first row is a heading); with one cell selected, the block around it |
| F3 | Column width |
| F9 | Screen options: colours (text, background, border, formula results, errors, headers, selection), font size, paper for printing, gridlines on screen (and their colour) and on paper. Up/Down choose, Left/Right change, Esc closes; the choices are saved |
| F4 | Format the selection: general, number, currency, percent, date (after Ctrl+Space, the whole column, also for numbers typed later) |
| Ctrl+L | Open a file (`.tsh` or `.csv`) with the picker |
| Ctrl+S / Ctrl+Shift+S | Save / save under another name (the picker again; a name that exists asks before it is replaced) |
| Ctrl+Shift+X | Quit |
| F1 | Help: type to search it; Backspace edits the search, Esc clears it, then closes |

## Printing

| Keys | Action |
|------|--------|
| Ctrl+V | Print preview of the selected cells, or of the whole sheet (PgUp/PgDn page, arrows scroll, P switches Letter / A4, G gridlines on paper, Esc closes) |
| Ctrl+O | Output: a PDF or a text file |

## The file picker

One pane, in the style of tiepick. Typing goes to the edit line at the bottom.

| Keys | Action |
|------|--------|
| Up / Down / PgUp / PgDn | Move the highlight |
| Home or Left / End | First / last entry (when the edit line is empty) |
| Enter | Open the highlighted folder or file; with text typed: open that path, or the entry it starts, or (saving) accept the name |
| Backspace | Parent folder (when the edit line is empty) |
| Tab | Next file filter (sheets, TieSheet, CSV, all files) |
| F2 | Places: home, the top, mounted drives, GTK bookmarks (drives on Windows) |
| F7 | Make a folder |
| F10 | Accept (Open, or Save in the folder shown with the name typed) |
| Ctrl+H | Show / hide hidden files |
| Esc | Clear the edit line, then cancel |

When saving, moving the highlight onto a folder and pressing Enter opens it and keeps the name you typed.
