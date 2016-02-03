Differences of this extended simulation and basic [pyage-forams](https://github.com/maciek123/pyage-forams) is in making grid with cells.

In this extension you must choose number (length) of rows instead of list with size of every dimension in grid. And enviroment make 3D grid with rows (length - number of rows). Each row contain 2D list with cells. First row contain only one cell. Every next row contain 4 times more cells than previous row and next cells are 4 times smaller.
Cell has parameter cell_size - this is volume of cell. In first row volume is length-1 and it decrease by 1 to next row until it is equal 1 in last row.

It is not universal because for each cell there are choosed calculated range of indexes of neighbours. For previous row (4 times less cells) it is from ceil(x/2)-1 to ceil(x/2) where x is index of cell for which we getting neighbours and for the next row range is from 2x-1 to 2x+2. This ranges are for y and z arguments and for x argument it is like before from x-1 to x+1.

It can be extended by choosing different number of neighbours in single row, but it needs better algoritm to making grid (not by 3D array) because it is difficult to make this with this in that way.